# dev-workflow

Video-local 조직(`video-analyzer` · `video-api` · `video-ui`)의 Claude Code 플러그인과, 그 스킬의 선택 정확도를 평가 · 개선하는 도구.

## 설치

세 레포에는 project 범위로 켜 두었다 (각 레포 `.claude/settings.json`, 레포를 열면 설치를 묻는다). 직접 설치할 때:

```
claude plugin marketplace add Video-local/dev-workflow --scope project
claude plugin install esports-dev@esports --scope project
claude plugin marketplace update esports   # dev-workflow 를 푸시한 뒤 설치본 갱신
```

스킬·훅을 고쳐 푸시할 때는 `plugins/esports-dev/.claude-plugin/plugin.json`의 `version`도 올린다. 버전이 같으면 `claude plugin update esports-dev@esports`가 "이미 최신"으로 보고 설치본을 바꾸지 않는다.

## 스킬 (`plugins/esports-dev/skills/`)

| 스킬 | 하는 일 |
|---|---|
| `local-up` | ui · api · analyzer · MinIO 를 한 번에 띄우고 끄기 |
| `import-game` | op.gg 경기 정보와 analyzer 결과 폴더를 api DB 에 등록 |
| `add-endpoint` | 엔드포인트 추가 · 변경 때 api · ui · analyzer 를 같이 고치기 |
| `add-stage` | analyzer 파이프라인에 분석 단계 추가 |
| `run-tests` | 세 레포 테스트를 컨테이너 안에서 돌리고 실패만 보기 |
| `rebundle` | 단계를 다시 돌리지 않고 analyzer.json(+ 드라마 옆 파일)을 다시 묶어 DB 에 다시 저장 |

커밋 규칙처럼 항상 적용되는 내용은 스킬이 아니라 각 레포 `CLAUDE.md`에 둔다.

## 구조

```
.claude-plugin/marketplace.json
plugins/esports-dev/
  .claude-plugin/plugin.json
  skills/<스킬>/SKILL.md
  scripts/dev.sh             # local-up 이 부르는 실행 스크립트
  hooks/usage.py             # 스킬 사용 기록 훅 (hooks.json)
evals/cases/<스킬>.jsonl     # 테스트 요청 (스킬마다 써야 하는 요청 10 + 쓰면 안 되는 요청 7~8, 개선용 train · 검증용 val)
evals/run.py                 # 선택 평가
evals/worker.py              # 화면에서 요청한 평가를 맥에서 돌리는 실행기
evals/improve.py             # 설명 자동 개선 (실패 분석 → 수정안 → 전후 비교 → PR)
evals/history/<스킬>/        # 개선 시도 기록
evals/classify.py            # 유지 · 개선 · 비활성화 후보 분류
evals/policy.json            # 분류 기준값
evals/reports/               # 분류 보고서
POLICY.md                    # 분류 기준
evals/results/<묶음>.jsonl   # 평가 실행 기록
```

## 검사 (CI)

`python3 evals/check.py`: 모델을 부르지 않고 플러그인 매니페스트, SKILL.md 머리말(name · 1,024자), 테스트 요청(필드 · id 중복 · kind 와 정답의 짝 · 정답 스킬이 있는가), policy.json, 훅 · dev.sh 를 검사한다. `.github/workflows/ci.yml`이 푸시·PR 마다 돌린다.

## 선택 평가

```
python3 evals/run.py                      # 전체 99개 × 2번, sonnet (약 198번, 입력 약 630만 토큰)
python3 evals/run.py --split val --repeat 3
python3 evals/run.py --report evals/results/<파일>.jsonl
```

요청마다 `claude -p`를 해당 레포 폴더에서 실행해 첫 도구 호출만 읽고 끊는다. 첫 호출이 Skill 이 아니면 스킬을 안 쓴 것으로 본다.
첫 도구의 입력(Bash 명령, Read 파일 경로 등, 200자까지, 홈 경로는 `~`)을 `first_input`으로 남겨 스킬 대신 무엇을 하려 했는지 본다.
video 세 레포(video-analyzer · video-api · video-ui)는 이 레포와 같은 폴더에 나란히 있어야 한다 (다르면 `--root` 또는 `ESPORTS_ROOT`).

`--post http://localhost:8002` 를 주면 실행 기록을 video-api 로 보내고, video-ui 의 `/skills/` 화면에서 볼 수 있다.

## 화면에서 평가 실행

`/skills/` 화면의 "평가 실행"은 요청만 등록한다. api 는 Docker 안이라 `claude` 를 실행할 수 없어서(로그인과 레포가 맥에 있다), 맥의 실행기가 가져가 돌린다.

- `dev.sh up`이 실행기를 백그라운드로 같이 켜고 `dev.sh down`이 끈다 (로그 `dev.sh logs worker`). 실행기가 떠 있어도 켠 뒤 `worker.py`가 바뀌었으면 `up`이 다시 켠다. 실행기만 다시 켜기: `dev.sh worker`
- 실행기는 화면의 **평가 실행 허용**을 켜야 요청을 가져간다. 기본은 꺼짐 (구독 한도를 쓰는 실행의 안전장치)
- 화면에 실행기 연결 상태(30초 안에 소식이 있었는가)가 보인다

```
python3 evals/worker.py        # 끄려면 Ctrl+C
python3 evals/worker.py --sync # 평가 없이 테스트 요청만 맞춤
```

**고칠 방법**: 정답이 맞는데도 틀린 요청마다 실행기가 레포 CLAUDE.md "스킬 먼저" 목록을 보고 진단해 화면에 보낸다 (`POST /skills/fixes`, 모델 호출 없음). 화면의 버튼은 실행기 작업이 된다.

| 버튼 | 실행기가 하는 일 |
|---|---|
| 적용하고 틀린 요청 다시 재기 | 그 레포 CLAUDE.md "스킬 먼저" 끝에 한 줄을 넣고, 그 요청을 `results/recheck-<모델>.jsonl`로 다시 잰다 (`run.py --replace`) |
| 커밋하기 | 넣은 줄을 그 레포에 `docs/CLAUDE.md 에 <스킬> 스킬 안내 추가`로 커밋 (푸시는 안 함) |
| 수정안 받기 | `improve.py --propose-only`: 수정안만 기록하고 화면에 보낸다 (LLM 1번) |
| 이 안으로 평가하기 | `improve.py --use-try N --max-tries 1 --repeat 1 --pr`: 받아 둔 수정안을 평가하고 채택되면 PR |

화면에서 "틀린 요청만"을 고르면 그 요청 id 만 `run.py --case`로 돌린다. `improve.py --post <api>`는 시도 기록(`evals/history/<스킬>/log.jsonl`)도 보내 화면의 "설명 개선 시도"에 나온다 (기록만 보낼 때 `--post-history`).

화면에서 추가한 테스트 요청, "틀린 요청" 표에서 바꾼 정답·뺀 요청은 실행기가 `evals/cases/*.jsonl`에 반영한다 (커밋은 사람이).
결과 파일에는 돌릴 때의 정답이 남아 있지만 `run.py --report`, `improve.py`, `classify.py`는 지금 테스트 요청의 정답으로 다시 판정하고, 뺀 요청은 버린다.

- `improve.py`는 시도마다 두 단계만 잰다: 기준에서 틀렸던 요청만 1번(하나도 안 고쳐지면 기각) → 이 스킬의 "쓰면 안 되는" 요청 1번(스킬을 고르면 기각, 고른 것만 1번 더 확인). 시도 한 번에 최대 약 10번이다. 이 스킬의 써야 하는 요청과 다른 스킬 요청의 전체 회귀는 채택된 수정안에만, PR 머지 전에 `run.py`로 한 번 돌린다 (PR 본문에 명령). `--dry-run`이 경우별 실행 수와 토큰을 보여 준다. 한도로 멈춰 로그에 없는 시도의 평가 기록(`try<N>.jsonl`)은 다음 실행 때 `try<N>-stopped-*.jsonl`로 옮기고 쓰지 않는다
- 세 레포에는 플러그인이 project 범위로 설치돼 있지만, 평가는 `--plugin-dir` 평가본이 같은 이름의 설치본을 대신한다. `run.py`는 실행마다 시작 정보(init)에서 올라온 `esports-dev`가 평가본 한 벌인지 보고, 아니면 평가 전체를 멈춘다

## 사용 기록

플러그인을 설치하면 훅(`plugins/esports-dev/hooks/usage.py`)이 esports-dev 스킬 호출을 기록한다.

- 남기는 것: 스킬 이름, 부른 레포 폴더 이름, 성공 여부, 걸린 시간, 토큰 수, 도구 호출·오류 수, 시각. 요청 문장과 대화 내용은 남기지 않는다
- 성공 = 스킬을 부른 턴이 끝까지 감. 실패 = 끝나기 전에 끊기고 새 요청이 들어옴
- 항상 `~/.claude/esports-dev/usage.jsonl` 에 먼저 적고, video-api 가 켜져 있으면 안 보낸 줄을 `POST /skills/usage` 로 보낸다 (주소는 `ESPORTS_API`, 기본 `http://localhost:8002`)
- 선택 평가가 띄운 세션은 기록하지 않는다

## 설명 자동 개선

```
python3 evals/improve.py --skill add-endpoint --propose-only   # 수정안만 받아 보기 (평가 안 돌림)
python3 evals/improve.py --skill add-endpoint                  # 최대 3번 시도, 채택되면 SKILL.md 를 고침
python3 evals/improve.py --skill add-endpoint --pr             # 채택되면 브랜치와 PR 까지
```

1. 개선용(train) 실패 요청과 지난 시도 기록을 `claude -p`에 주고 원인 종류(범위 · 우선순위 · 앞부분 · 경계) 하나와 가설, 새 설명을 받는다
2. 플러그인 복사본에 적용해 기준에서 틀렸던 요청만 1번씩 돌린다. 하나도 안 고쳐지면 기각
3. 그 스킬의 "쓰면 안 되는" 요청을 1번씩 돌린다. 스킬을 고른 요청은 1번 더 돌려 두 번 다 고르면 기각 (설명을 넓히다 생기는 오선택)
4. 둘 다 통과하면 채택한다. 기각이면 결과를 다음 시도에 알려 준다. 채택된 수정안은 PR 머지 전에 전체 회귀를 한 번 돌린다

시도 한 번에 선택 평가 최대 약 10번(입력 약 33만 토큰)이다. 돌리기 전에 `--dry-run`으로 경우별 실행 수와 토큰을 본다.

수정안을 만드는 쪽에는 검증용 요청 문장을 보여 주지 않는다. 시도마다 가설·변경·요청별 전후 결과가 `evals/history/<스킬>/log.jsonl`에 남는다.
채택된 결과는 `evals/results/after-1-<모델>.jsonl`에 쌓여 화면의 "수정 후 1차"로 보인다.

## 지금 결과 (Sonnet)

| 결과 | 실행 | 정확도 | add-endpoint | import-game | local-up |
|---|---|---|---|---|---|
| `baseline-sonnet` (11-16~17, 처음) | 90 | 80% | 33% (4/12) | 50% (3/6) | 100% (2/2) |
| `after-1-sonnet` (11-18, 레포 CLAUDE.md 에 "스킬 먼저" 안내) | 36 | 94% | 100% | 100% | 83% |
| `after-2-sonnet` (11-22, 어려운 요청 18개 추가) | 106 | 98% (104) | 90% (18/20) | 100% | 100% |

스킬별 숫자는 재현율(써야 할 때 고른 비율)이고, **실행 당시 정답으로 판정한 값**이다 (12-04: 전에는 지금 정답으로 다시 판정해 after-2 가 102 로 보였다. `run.py --report --rejudge`·화면 "지금 정답으로 다시 판정" 으로 따로 본다).
12-04 정리: 처음(`baseline-*`)·`after-*` 결과는 **고정**이다. 11-25 에 같은 파일에 덧붙은 실행은 `current-sonnet`(27번, 93%)·`after-1-extra-sonnet`(10번)으로 옮겼다 (원본 `results/archive/2026-12-04/`). 고정 파일에 새 실행을 붙이지 않는다: `run.py --resume` 은 `--force` 가 있어야, `improve.py`·화면 평가 요청은 `current-<모델>` 에 쓴다. 요청 문장이 batch 마다 다르므로 비교는 화면의 "공통 요청만" 으로도 본다 (처음 9/20 → after-2 28/28).
오선택(다른 스킬을 고름)은 after-1 의 1번(local-up-n3)뿐이다.
틀린 것은 전부 "스킬 대신 Bash · Read 부터" 형태였다. 남은 누락 1개(`add-endpoint-s7` "숏폼 목록에 파일 크기도 보이게")로 설명 개선을 시도했다: 시도 3(원인: 우선순위) 기각, 시도 4(원인: 경계)는 사용 한도로 평가 전에 멈췄다 (`evals/history/add-endpoint/`). 분류 보고서: [evals/reports/classify-2026-11-22.md](evals/reports/classify-2026-11-22.md) (3개 모두 유지)

## 유지 · 정리 분류

```
python3 evals/classify.py --out evals/reports/classify-<날짜>.md
```

사용 기록, 선택 평가, 개선 시도 기록으로 스킬을 유지 / 개선 / 비활성화 후보 / 보류로 나눈 보고서를 만든다. 아무것도 바꾸지 않는다. 기준은 [POLICY.md](POLICY.md).
