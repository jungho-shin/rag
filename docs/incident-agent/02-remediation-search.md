# 02. 대응 방안 탐색 — 초안

원인 분석(②)이 끝난 뒤, 원인 후보마다 **근거가 있는 대응 방안**을 찾아 보고에 붙인다. 에이전트는 방안을 찾고 제안만 하며, 실행하지 않는다(읽기 전용 원칙 유지).

![도구 계약 다이어그램](images/architecture.svg)

## 1. 흐름에서의 위치

```
① 고정 첫 조회 → ② 원인 분석 루프 → ③ 대응 방안 탐색 → ④ 분석·대응 보고
```

- ③의 입력: ②가 확정한 원인 후보 목록 `[{cause_id, 설명, 확신도, 대상 service/dag_id/task_id, 오류 템플릿}]`
- ③은 확신도 상위 3개 후보까지만 탐색한다.
- ②에서 원인 후보가 하나도 없으면 ③은 "증상 기준" 검색 한 번만 하고, 결과는 "원인 미확정 상태의 일반 조치"로 표시한다.

## 2. 대응 방안의 출처 (우선순위 순)

| 순위 | 출처 | 도구 | 이유 |
|---|---|---|---|
| 1 | 확정 장애 사례의 조치 | `case_search` | 같은 환경에서 실제로 효과가 확인된 조치 |
| 2 | 사내 위키 런북 절차 | `runbook_search` → `runbook_get` | 공식 절차, 사전 확인·롤백 단계 포함 |
| 3 | 과거 조치 결과 통계 | `execution_history` (`remediation_outcomes`) | 같은 DAG/태스크에서 재시도·재실행이 성공한 비율 |

규칙
- 출처가 없는 조치는 제안하지 않는다. LLM이 일반 지식으로 만든 조치는 "참고(근거 없음)"로 분리 표시하고 기본값은 숨김.
- 런북은 원인 판단에서는 보조 근거지만, 대응 방안에서는 1급 근거다.
- 런북 `updated_at`이 1년 이상 지났거나 사례 조치와 충돌하면 "확인 필요" 표시.

## 3. 탐색 절차

원인 후보 하나에 대해:

1. `case_search(query=원인 설명 + 오류 템플릿, filters{service, component})` — 유사 확정 사례 top 5, 각 사례의 `resolution`, `action_type`, `outcome`.
2. `runbook_search(query=원인 설명, filters{service})` — 관련 런북 섹션 top 3.
3. 상위 1~2개 런북 섹션은 `runbook_get(doc_id, section)`으로 절차 전문(단계·사전 확인·롤백)을 가져온다.
4. 대상이 Airflow DAG이면 `execution_history(template_id=remediation_outcomes, dag_id, days=90)` — 조치 유형별 성공률.
5. 같은 조치를 묶고(`action_type` 기준) 순위를 매긴다: 사례 수·성공률 > 런북 존재 > 유사도.

## 4. 세션 예산 (③ 전용, ② 예산과 별도)

| 항목 | 초기값 |
|---|---|
| 탐색할 원인 후보 수 | 3 |
| 도구 호출 수 | 원인 후보당 5, 전체 12 |
| 벽시계 시간 | 1분 |

## 5. 보고서의 대응 방안 형식

```json
{
  "cause_id": "c1",
  "remediations": [
    {
      "action": "upstream 테이블 적재 완료 확인 후 해당 태스크만 clear 재실행",
      "action_type": "rerun_task",
      "evidence": [
        {"kind": "case", "ref": "case-2025-0412", "outcome": "resolved"},
        {"kind": "runbook", "ref": "wiki:airflow-runbook#upstream-지연", "updated_at": "2026-05-02"},
        {"kind": "stat", "ref": "remediation_outcomes?dag_id=...", "value": "rerun 성공 14/16 (90일)"}
      ],
      "precheck": ["upstream DAG 상태 success 확인"],
      "risk": "low",
      "requires_approval": false,
      "rollback": "해당 없음"
    }
  ],
  "unsupported_suggestions_hidden": 1
}
```

- `risk`: low(재시도·재실행) / medium(설정 변경·리소스 증설) / high(데이터 삭제·롤백·스키마 변경). medium 이상은 `requires_approval: true`.
- 실행 버튼은 두지 않는다. 링크는 런북·사례·Airflow UI로만 연결한다.

## 6. 데이터 요구사항 (색인 DAG에 추가)

- 확정 장애 사례 컬렉션 필드: `symptom`, `root_cause`, `resolution`, `action_type`, `outcome(resolved/partial/failed)`, `occurred_at`, `service`, `component`.
- 런북은 섹션 단위로 청킹하고 `doc_id`, `section`, `updated_at`, `steps[]`를 메타데이터로 저장해 `runbook_get`이 절차 전문을 돌려줄 수 있게 한다.
- StarRocks `remediation_outcomes`: 보고서에서 사람이 채택한 조치와 결과를 기록. 야간 DAG가 결과가 확정된 건을 사례 컬렉션에 다시 색인한다(대응 지식이 쌓이는 고리).

## 7. 열린 질문

1. 확정 장애 사례(포스트모템)는 현재 어디에 어떤 형식으로 남고 있나? 조치·결과 필드가 없으면 추출 단계가 필요하다.
2. 런북에 표준 섹션(증상/원인/조치/롤백)이 있나, 자유 형식인가?
3. 채택한 조치와 결과를 누가 기록하나(보고서에서 버튼, 알림 채널 반응, 수동 입력)?
