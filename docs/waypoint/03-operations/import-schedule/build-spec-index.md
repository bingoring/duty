---
build-spec: import-schedule
stage: 03-operations/14-import-schedule
status: QUESTIONS_OPEN
depth: standard
updated: 2026-12-26
---

# Build Spec — 종이 근무표 가져오기 (`db:import-schedule`)

## §0. 개요 & 범위

- **목표:** 사용자·이력이 있는 DB에 간호사 종이 근무표를 확정 근무표로 넣고, 이미 확정된 달은 다른 칸만 바꾼다.
- **SoT:** 일회용 스크립트 `.local/paper-sync/sync.mts`·`verify.mts`(동작), `.local/nurse-schedule-2026-11_2027-01.txt`(형식). 둘 다 저장소 밖이라 필요한 내용은 이 문서에 옮겼다.
- **범위 밖:** 사용자·원장·마감·휴가 신청 쓰기, 의사 근무표, 화면, 마이그레이션, 운영 DB 반영.
- **깊이:** `standard` — 확정 데이터를 덮어쓰지만 화면과 DB 구조 변경이 없다. 아티팩트는 이 문서에 접어 넣었다.

## §1. 분해

| 단위 | 책임 | 의존 | 신규/기존 |
|---|---|---|---|
| `seed/paper-schedule.ts` | 파일 글자 → 달·사람·칸. DB를 쓰지 않는다 | `@duty/domain` | 신규 |
| `seed/nurse-schedule.ts` | `importNurseSchedule(db, months, opts)`: 검증·비교·쓰기·보고 | `plans/lock`, `schedule/load`, `schedule/input`, `swaps/invalidate`, `rules/service` | 신규 |
| `seed/import-schedule.ts` | 명령줄, 출력 | 위 둘 | 신규 |
| `seed/history.ts` | `markSleeping`을 내보내고 「먼저 살릴 날짜」 인자를 더한다 | — | 기존 |
| `package.json`(루트·web) | `db:import-schedule` | — | 기존 |

## §2. 아티팩트 인덱스

| 아티팩트 | 상태 | 링크 / N/A 사유 |
|---|---|---|
| domain-entities | ✅ | 아래 §A |
| business-rules | ✅ | 아래 §B |
| business-logic-model | ✅ | 아래 §C |
| frontend-components | N/A | 화면을 바꾸지 않는다 |

## §A. domain-entities

### 입력 파일

```
# 설명 줄
[2026-11]
한수정|0|0|S S 특* …(그 달 날 수만큼)|0|0|0|0|-|0
박서연|2|3|D E* N N O O …|1|3|0|0|0|0
```

- 줄 = `이름|이월off|이월N|칸들|누적off|ⓡN`에 뒤 열이 더 있어도 된다(특휴·개원·검진·보는 읽지 않는다). 이름 대신 사번도 된다.
- 이월off·누적off는 음수와 소수를 받는다. 누적off·ⓡN이 `-`이면 비교하지 않는다. ⓡN이 `-`이면 슬리핑오프는 `floor((이월N + 그달 N) ÷ 기준)`이다(`history.ts`와 같다).
- 칸 끝의 `*` = 빨간 글자(신청 반영).

| 기호 | code | 종류 | 기호 | code | 종류 |
|---|---|---|---|---|---|
| D·E·N·S | 그대로 | | 공 | LEAVE | `official` |
| O | OFF | `regular`(일부는 `sleeping`) | 청 | LEAVE | `family` |
| 특 | OFF | `special` | 병 | LEAVE | `sick` |
| 개 | OFF | `founding` | 연 | AL | |
| 보 | OFF | `edu_cont` | 검 | S | `checkupHalf = true` |
| 노 | OFF | `edu_union` | - | 칸 없음 | |

「병·보·노」는 이번 파일에는 없지만 `deploy/history/excel_to_bundle.py`가 다루는 표기라 함께 받는다.

### 결과

```ts
type ImportResult = { ok: false; errors: string[] } | { ok: true; saved: boolean; months: MonthReport[] }
type MonthReport = {
  year: number; month: number
  before: MonthPlanStatus | null        // null = 계획이 없던 달
  cells: number
  changes: { name: string; date: string; before: string; after: string }[]  // 근무가 바뀐 칸(확정된 달만)
  sleepingMoved: number                 // off ↔ 슬리핑 off만 바뀐 칸
  marksChanged: number                  // 신청 표시만 바뀐 칸
  swapsInvalidated: number
  balances: { name: string; kind: 'carry' | 'calc'; app: Balance; paper: Balance }[]
  staffing: { date: string; duty: 'D' | 'E' | 'N'; count: number }[]        // 최소~최대 밖
  warnings: string[]
}
```

## §B. business-rules

### 거부 (파일 전체, 아무것도 쓰지 않는다)

| ID | 조건 |
|---|---|
| R-IMP-1 | 달 머리 `[YYYY-MM]`이 없거나 틀림, 같은 달이 두 번, 모르는 기호, 칸 수 ≠ 그 달 날 수, 숫자가 아닌 이월·누적 |
| R-IMP-2 | 이름이 간호사 명단에 없음, 같은 이름이 둘 이상(사번으로 적으라고 안내), 한 달에 같은 사람이 두 번. 의사는 대상이 아니다 |
| R-IMP-3 | 그 달에 재직 중이거나 이미 칸이 있는 간호사가 파일에 없음. 칸을 지우지 않고 거부한다 |
| R-IMP-4 | 마감(CLOSED)된 달. `--replace`여도 거부한다 |
| R-IMP-5 | 마감된 달보다 앞선 달. 원장에 이미 반영된 잔여치에 증감이 한 번 더 더해진다 |
| R-IMP-6 | 확정(CONFIRMED)된 달인데 `--replace`가 없음 |
| R-IMP-7 | 재직 중인 간호사 관리자가 없음(확정한 사람으로 적을 사람이 없다) |

### 쓰기

- R-IMP-10: `--apply`가 없으면 같은 트랜잭션에서 모두 되돌린다. 여러 달이 든 파일은 모두 저장되거나 모두 저장되지 않는다.
- R-IMP-11: 확정 전 달과 계획이 없는 달은 확정으로 만든다. 계획이 없으면 `defaultPlanDates`로 만든다. `confirmedBy` = 간호사 관리자(표 순서가 가장 앞), `ruleVersion` = 최신, `confirmedCandidateId` = null.
- R-IMP-12: 이미 확정된 달은 계획 행을 바꾸지 않는다. 다른 칸만 넣고·고치고·지운다(`-`로 적힌 칸은 지운다).
- R-IMP-13: 칸 비교는 세 가지로 나눈다.
  - **근무 변경:** `code`·`offKind`·`leaveKind`·`checkupHalf` 중 하나가 다름. 미리보기에 한 줄씩 보여 준다.
  - **슬리핑 표시만:** `regular ↔ sleeping`. 쓰되 개수만 보여 준다.
  - **신청 표시만:** `source`가 `auto ↔ requested`. 쓰되 개수만 보여 준다. 근무가 같은 칸의 `admin`·`swap` 표시는 그대로 둔다.
- R-IMP-14: 슬리핑오프는 앱에 이미 `sleeping`인 날짜(종이에서도 O인 칸)를 먼저 고르고, 모자라면 `markSleeping`의 순서(N 바로 뒤 → 앞쪽, 신청 칸은 나중)를 따른다. 상근자(`fixed_weekday`)는 표시하지 않는다. 기준은 규칙의 `sleepingOffPerN`이다.
- R-IMP-15: 근무가 바뀐 칸이 걸린 대기 중 교환 요청은 `invalidateSwapsForCells`로 무효로 한다(R-SWAP-9).
- R-IMP-16: 원장(`balance_entries`)·마감(`month_settlements`)·휴가 신청(`leave_requests`)·근무 신청(`shift_requests`)은 쓰지 않는다.
- R-IMP-17: 변경 기록(`cell_edit_logs`) — **Q1**. 남긴다면 근무 변경만, `editedBy` = 간호사 관리자, `reason` = `import`(`EDIT_REASONS`에 추가). 칸의 `source`는 종이 값이다.

### 보여 주기만 하는 것

- R-IMP-20: `planSettlements`의 이월·누적 OFF·잔여 N을 종이와 비교한다. 증감이 같고 시작 값만 다르면 `carry`(이월만 다름), 증감이 다르면 `calc`(계산 다름)다.
- R-IMP-21: D·E·N 인원은 검사기(`checkSchedule`)의 `H-STAFF`·`H-STAFF-MAX`로 센다. 그래서 3인 배정 기간의 신규는 빼고, 수간호사는 그 근무일 때만 센다(화면과 같다).
- R-IMP-22: 경고 — 슬리핑오프 수가 정수가 아니거나 음수(이때는 `floor((이월N + 그달 N) ÷ 기준)`을 쓴다), 슬리핑오프로 표시할 O가 모자람, 재직 중인데 `-`, 재직 기간 밖인데 근무, 승인된 휴가 날짜인데 D·E·N 또는 검진이 아닌 S.

## §C. business-logic-model

1. 파일을 읽고 해석한다. 오류를 모두 모아 한꺼번에 보여 준다(R-IMP-1).
2. 트랜잭션을 연다. `lockMonthClosing` → 파일에 있는 달의 계획 행을 연·월 순으로 잠근다(`plans/lock.ts`의 순서).
3. R-IMP-2~7을 검사한다. 하나라도 걸리면 되돌리고 오류 목록을 돌려준다.
4. 달마다 칸을 만들고(슬리핑 표시 포함) 쓴다. **모든 달을 쓴 뒤** 5로 간다. 정산이 다음 달 1일 칸을 보기 때문이다.
5. 달마다 정산·인원·경고를 만든다.
6. `apply`가 아니면 되돌린다. 보고서는 두 경우가 같다.

명령은 맨 위에 대상 DB(`호스트:포트/DB 이름`, 비밀번호 없음)를 적고, 오류가 있으면 종료 코드 1로 끝난다. 이름이 출력되므로 출력은 저장소·PR·이슈에 붙이지 않는다.

## §3. 미해결 질문

- [ ] Q1: `--replace`에서 변경 기록을 남길지 (R-IMP-17) → 스테이지 문서 「검토 요약」

## §4. 구현 체크리스트

- [ ] `markSleeping` 내보내기 + 살릴 날짜 인자
- [ ] `paper-schedule.ts` + 단위 테스트
- [ ] `nurse-schedule.ts` + 통합 테스트
- [ ] `import-schedule.ts`, `package.json` 두 곳
- [ ] `docs/operations.md` 3절, README의 명령 목록(있으면)

## §5. 검증 계획

- [ ] `format:check`·`typecheck`·`lint`·`test` 통과
- [ ] PR 브랜치에 base merge 커밋 없음
- [ ] 통합 테스트(`nurse-schedule.int.test.ts`, 개발 시드의 가명 명단과 2026-10 확정본 위에서)
  - 미리보기: `month_plans`·`schedule_cells`·`cell_edit_logs` 행이 그대로(새로 만든 계획도 남지 않음)
  - 저장: 두 달을 한 파일로, 상태·칸·신청 표시·검진·슬리핑오프
  - 덮어쓰기: 바뀐 칸만 바뀌고 `admin`·`swap` 표시 유지, 대기 교환 무효, `balance_entries`·`month_settlements`·`leave_requests`는 앞뒤가 같음
  - 거부: `--replace` 없음, 마감된 달, 마감된 달보다 앞선 달, 명단에 없는 이름, 빠진 사람 — 두 달 파일에서 한 달만 걸려도 쓰기 0
- [ ] 로컬 전용 DB에서 명령을 한 번 돌려 출력 확인(가명으로 바꾼 파일). 운영 DB에는 연결하지 않는다

## §6. NFR

N/A (standard)

## §7. 편차 로그

| SoT | 실제 구현 | 사유 |
|---|---|---|
