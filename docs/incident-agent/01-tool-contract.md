# 01. 도구 계약 (읽기 전용 도구 스펙) — 초안

장애 분석 에이전트가 호출하는 도구의 입력·출력·상한을 정의한다. 가드레일(읽기 전용, 쿼리 템플릿, 민감정보 마스킹)은 프롬프트가 아니라 이 계층에서 강제한다.

![도구 계약 다이어그램](images/architecture.svg)

## 0. 전제

- 폐쇄망. 외부 인터넷/외부 API 없음.
- 에이전트는 독립 서비스로 실행한다(입력: Grafana 알림 웹훅, 사용자 질문).
- LLM·임베딩 모델은 미정. 아래 인터페이스만 만족하면 교체 가능하다.
- 저장소 역할: 로그 = OpenSearch, 사례·런북 벡터 = Milvus 2.6, 실행 이력 = StarRocks, 실행 상태 = Airflow REST API.

## 1. 모델 인터페이스 (교체 가능)

```python
class ChatModel(Protocol):
    def chat(self, messages: list[Message], tools: list[ToolSpec] | None,
             max_tokens: int, temperature: float = 0.0) -> ChatResult: ...
    # ChatResult = { text | tool_calls[{name, arguments(JSON)}], usage{in, out} }

class Embedder(Protocol):
    model_id: str          # 색인 시점 모델과 검색 시점 모델 일치 검사에 사용
    dim: int
    def embed(self, texts: list[str], kind: Literal["query", "passage"]) -> list[list[float]]: ...

class Reranker(Protocol):   # 선택
    def rerank(self, query: str, docs: list[str], top_k: int) -> list[tuple[int, float]]: ...
```

모델에 요구하는 최소 조건:
- tool calling을 네이티브로 지원하거나, JSON 스키마 강제 출력(guided decoding)으로 같은 형태를 낼 수 있을 것. 어댑터가 둘 중 하나로 `tool_calls`를 만든다.
- 한국어·영어 혼합 텍스트(로그, 위키) 처리.
- 컨텍스트 길이는 설정값(`model.max_context`)으로 받고, 도구 결과 크기 상한(아래 2절)을 그에 맞춰 계산한다.

`Embedder.model_id`는 Milvus 컬렉션 메타데이터에 저장하고, 검색 시 불일치하면 검색을 거부한다(모델 교체 시 재색인 강제).

## 2. 공통 규약

| 항목 | 규칙 |
|---|---|
| 쓰기 | 금지. 모든 백엔드 계정은 읽기 전용 권한만 가진다. |
| 쿼리 | 자유 쿼리 금지. `template_id` + 파라미터만 받는다. 파라미터는 스키마 검증 후 바인딩. |
| 시간 범위 | 호출당 최대 6시간, 장애 기준 시각 ±24시간 바깥은 거부. |
| 결과 크기 | 호출당 직렬화 후 최대 8KB(설정값). 넘치면 요약·절단하고 `truncated: true`. |
| 마스킹 | 결과가 LLM에 들어가기 전 도구 계층에서 적용(IP 끝자리, 이메일, 토큰/키 패턴, 주민·전화번호 등). 원문은 링크로만. |
| 근거 참조 | 모든 결과 항목에 `evidence_ref`(id + 원문 링크)를 붙인다. 보고서의 근거는 이 값만 인용 가능. |
| 예산 | 각 호출은 세션 예산(단계 수, 도구 호출 수, 누적 조회 시간 범위)에서 차감. 초과 시 `budget_exceeded` 오류. |
| 감사 | 호출마다 (세션 id, 도구, 파라미터, 결과 건수, 소요 시간)을 StarRocks `agent_tool_calls`에 기록. |

공통 오류 형식: `{ "error": "invalid_param | out_of_range | budget_exceeded | backend_timeout", "detail": "..." }`. 오류도 LLM에 그대로 돌려주어 다음 행동을 고르게 한다.

## 3. 도구 목록

### 3.1 로그 (OpenSearch)

**`log_search`** — 템플릿 쿼리로 로그를 찾아 로그 템플릿별로 묶어 반환
- 입력: `template_id`(예: `errors_by_service`, `by_trace_id`, `by_host`), `service`, `time_from`, `time_to`, `filters{level?, host?, trace_id?, keyword?}`, `limit ≤ 200`
- 출력: `groups[{log_template, count, first_ts, last_ts, samples[≤3, 마스킹], evidence_ref}]`, `total_hits`, `truncated`
- 비고: `keyword`는 match 쿼리에만 바인딩(정규식·스크립트 불가).

**`log_context`** — 특정 로그 한 건 앞뒤 문맥
- 입력: `doc_id`, `before ≤ 20`, `after ≤ 20`
- 출력: `lines[{ts, level, message(마스킹)}]`, `evidence_ref`

### 3.2 사례·런북 (Milvus 2.6)

**`case_search`** — 확정 장애 사례 검색 (원인 판단과 대응 방안 양쪽에 사용)
- 입력: `query`, `filters{service?, component?, since?}`, `top_k ≤ 10`
- 방식: dense 벡터 + BM25(Milvus 전문 검색) 하이브리드, RRF 결합, 선택적 Reranker.
- 출력: `items[{case_id, title, symptom, root_cause, resolution, action_type, outcome, occurred_at, score, evidence_ref}]`

**`runbook_search`** — 사내 위키 런북(보조 근거) 검색
- 입력: `query`, `filters{service?}`, `top_k ≤ 5`
- 출력: `items[{doc_id, title, section, snippet, updated_at, score, evidence_ref(위키 링크)}]`
- 비고: 원인 판단에서는 보조 근거(단독 사용 불가). 대응 방안(③)에서는 1급 근거. [02. 대응 방안 탐색](02-remediation-search.md) 참고.

**`runbook_get`** — 런북 섹션 절차 전문
- 입력: `doc_id`, `section`
- 출력: `{title, section, steps[], precheck[], rollback[], updated_at, evidence_ref}`
- 비고: `runbook_search` 결과에 나온 `doc_id`만 허용.

### 3.3 실행 상태·이력 (Airflow API, StarRocks)

**`dag_run_status`** — Airflow REST API(GET 전용 계정)
- 입력: `dag_id`, `run_id?`, `time_from?`, `time_to?`, `limit ≤ 20`
- 출력: `runs[{run_id, state, start, end, failed_tasks[{task_id, try_number, state}]}]`, `evidence_ref(Airflow UI 링크)`

**`task_log_tail`** — 실패 태스크 로그 끝부분
- 입력: `dag_id`, `run_id`, `task_id`, `try_number`, `tail_lines ≤ 200`
- 출력: `lines[마스킹]`, `evidence_ref`

**`execution_history`** — StarRocks 템플릿 쿼리
- 입력: `template_id`(예: `recent_failures_same_dag`, `duration_trend`, `failure_rate_by_task`, `remediation_outcomes`), `dag_id`, `days ≤ 30` (`remediation_outcomes`만 ≤ 90)
- 출력: `rows[≤50]`, `columns`, `evidence_ref(쿼리 템플릿 id + 파라미터)`

## 4. 세션 예산 (초기값, 평가로 조정)

| 항목 | 초기값 |
|---|---|
| ② 원인 분석 루프 단계 수 | 8 |
| 도구 호출 수 | 20 |
| 누적 로그 조회 시간 범위 | 24시간 |
| 벽시계 시간 | 3분 |
| ③ 대응 방안 탐색 | 원인 후보 3개, 도구 12회, 1분 (별도 예산) |
| LLM 누적 토큰 | 설정값(모델 확정 후) |

## 5. 열린 질문

1. 로그 링크는 OpenSearch Dashboards Discover URL로 충분한가, 아니면 별도 뷰어가 있나?
2. Grafana 알림 외에 메트릭을 직접 조회할 필요가 있나? (현재 도구 목록엔 메트릭 조회가 없음. 필요하면 Grafana/데이터소스 읽기 도구 추가)
3. 마스킹 대상 패턴 목록을 정한 사내 기준이 있나?
4. 분석 대상이 Airflow DAG 실패에 한정되나, 일반 서비스 장애도 포함하나? (포함이면 `dag_run_status` 외 서비스 상태 도구 필요)
