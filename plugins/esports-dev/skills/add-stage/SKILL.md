---
name: add-stage
description: video-analyzer 파이프라인에 분석 단계를 새로 만들거나 예정 단계(evaluate 등)를 구현한다 — pipeline/<영역>/<단계>.py 의 run · DEFAULT_PARAMS, schema.py 결과 모델, stages.py 등록, 장르별 단계 목록(analyzer pipeline/genres.py · api domain/common/genres.py), 결과를 analyzer.json 에 넣어 api 와 ui(단계 이름표)에 잇는다. "드라마 단계 추가", "등장인물 맞추기 단계 만들자", "evaluate 단계 구현해 줘", "새 분석 단계 만들자" 처럼 파이프라인 단계 자체를 만들 때 사용한다. HTTP 엔드포인트 추가는 add-endpoint, 로컬 실행은 local-up.
---

# add-stage — 파이프라인 단계 추가

단계는 `run(video, work_dir, params)` 함수 하나를 가진 모듈이고, 결과를 `outputs/<영상명>/work/<단계>.json`에 남긴다. 분석이 끝나면(중간에 실패해도) 장르에 맞는 `outputs/<영상명>/analyzer.json`(드라마는 옆 파일 show · faces · cuts · highlights · run.json 도)으로 묶이고, **api 는 이 결과 파일만 읽는다**. 기존 단계(`pipeline/audio/asr.py`, 드라마 `pipeline/drama/highlights.py`)를 먼저 읽고 같은 모양으로 만든다. 단계 모듈은 영역별 패키지(`audio/` 소리 · `screen/` 화면 · `game/` LoL 경기 이벤트·구간 · `shorts/` LoL 숏폼 후보 · `drama/` 드라마)에 둔다.

## 순서

1. **자리 · 장르 정하기.** `pipeline/stages.py`의 `STAGES` 순서에서 어디에 들어가는지, 어떤 앞 단계 결과를 읽는지, 어느 장르(lol · drama)의 단계인지 정한다. 순서가 바뀌면 사용자에게 확인한다.
2. **결과 모델.** `pipeline/schema.py`에 `<이름>Result`(pydantic)를 추가한다. 시간은 초(float)이고 구간은 `start_sec` / `end_sec`. 외부 서비스(TMDB · LLM)를 못 쓰면 멈추지 말고 `error`만 채운다 (analyzer.json 에서 실패한 단계로 보인다).
3. **단계 모듈.** `pipeline/<영역>/<단계>.py`:
   - 맨 위에 `DEFAULT_PARAMS`(설정 이름과 기본값, 주석으로 뜻)
   - `run(video: Path, work_dir: Path, params: dict | None = None) -> Path`
   - 앞 단계 결과는 `pipeline/io.py`의 `load_stage`(또는 `pipeline/bundle_parts.load`)로 읽고, 결과는 `save_stage(work_dir, "<단계>", result, p)`로 저장한다 (`schema_version`이 같이 붙는다)
   - 함수마다 독스트링(Args · Returns · Raises)
4. **등록.**
   - `pipeline/stages.py`의 `STAGES`와 `IMPLEMENTED`(단계 이름 → 모듈 경로)
   - `pipeline/genres.py`의 그 장르 `stages` (장르마다 모듈을 바꾸면 `modules`, 기본 설정은 `defaults`, 요청 context 에서 오는 설정은 `stage_params`)
   - api 는 고치지 않는다: analyzer `GET /genres`로 받아 쓴다 (2번 단계 목록, 8·9번 단계 검사, ui 영상 올리기·다시 실행 칸). analyzer 를 `docker compose restart analyzer` 하면 api 가 10분 안에 새 목록을 받는다
   - analyzer 서버는 코드를 자동으로 다시 읽지 않는다: `docker compose restart analyzer` 해야 `/jobs`가 새 단계를 받는다
5. **실행 확인.** 짧은 영상으로 그 단계만 돌린다.
   ```
   docker compose exec analyzer python -m pipeline /data/<영상 파일> --only <단계> --genre <lol|drama>
   ```
6. **analyzer.json 에 넣기.** api 가 쓸 결과는 그 장르 묶음(`pipeline/game/bundle.py` · `pipeline/drama/bundle.py`)에서 장면 트리(컷 · 대사 칸)에 넣고(드라마 header 는 영상 · 작품 정보 · 필드 설명서만, 본문이 아닌 결과는 옆 파일), 그 장르 `SCHEMA_VERSION` 뒷자리를 올린다. 단계 목록(`header.stages`)·실패(`header.stages_failed`)는 `pipeline/bundle_parts.py`가 장르 단계 목록으로 알아서 채운다. 묶음 테스트(`tests/test_bundle.py` · `tests/test_drama_bundle.py`)와 `docs/examples/*/analyzer.json`도 맞춘다.
7. **api 에 잇기 (`video-api`).** 저장은 따로 할 일이 없다 (analyzer.json 통째로 `Video.results`). 결과를 응답으로 주려면 `domain/common/bundle.py`로 꺼내는 엔드포인트를 add-endpoint 로 만든다.
8. **ui 에 잇기 (`video-ui`).** `web/views.py`의 `STAGE_LABELS`(단계 한글 이름) · `STAGE_NOTES`(진행 화면 설명) · `RUN_STAGE_LABELS`(다시 실행 칸), 장르마다 이름이 다르면 `GENRE_STAGE_LABELS` 등. 단계 결과가 있어야 보이는 탭이면 `GAME_TABS`.
9. **문서.** analyzer `README.md` 단계 표 · `CLAUDE.md` 구조, api · ui `CLAUDE.md`, 스펙 시트(api 작업이 끝난 뒤 한 번에: 2번 단계 이름, `genres` 탭).

## 알아 둘 것

- 새 패키지 · 모델이 필요하면 `requirements.txt`에 `==`로 고정하고 이미지를 다시 빌드한다. 로컬 가상환경을 만들지 않는다.
- 외부 API(TMDB · Gemini 등)를 부르는 단계는 1초에 한 번 이하로 부르고, 같은 입력이면 지난 응답을 다시 쓰게 해서(입력 해시) 비용을 아낀다.
- 화면 좌표를 쓰면 1920x1080 기준으로 맞춘다.
- `work/`는 중간 결과라 외부에 공개하지 않는다.
- 결과 모양을 바꾸는 변경은 analyzer.json 을 읽는 api(`domain/common/bundle.py`와 그것을 쓰는 엔드포인트)와 ui 까지 같이 본다.
