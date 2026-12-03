---
name: import-game
description: analyzer 분석 결과(outputs/<이름>/analyzer.json)를 video-api DB 에 넣는다 — LoL 경기 정보가 없으면 analyzer header 단계(op.gg 번호 · 세트)를, 드라마 작품·출연진이 없으면 드라마 header 단계(TMDB 작품 이름 · 회차)를 먼저 돌리고, 관리 명령 import_outputs(결과 폴더 이름, --match · --set · --lang · --title · --video). "이 경기 등록해 줘", "op.gg 32706 가져와", "드라마 결과 api 에 넣어 줘", "CLI 로 돌린 결과가 화면에 안 보여" 처럼 LoL 세트·드라마 회차 영상을 DB 에 등록할 때 사용한다. 분석 자체를 돌리는 데는 쓰지 않는다.
---

# import-game — 영상과 경기·작품 정보 등록 (LoL · 드라마)

api 는 analyzer 결과 폴더의 **`outputs/<이름>/analyzer.json`과 드라마 옆 파일**(show · faces · cuts · highlights · run.json, 3.5.0)만 읽는다 (단계 파일 `work/*.json`은 안 읽음). op.gg · TMDB 도 부르지 않는다: 경기 정보는 analyzer header 단계가 만들어 LoL analyzer.json 헤더에, 드라마 작품·출연진은 show.json 에 들어간다. compose 가 떠 있어야 한다 (안 떠 있으면 local-up).

명령은 `video-api` 폴더에서 실행한다.

## 순서

1. **결과 확인.** `../video-analyzer/outputs/<이름>/analyzer.json`이 있는지 본다. 이름은 영상 파일 이름에서 확장자를 뺀 것이다. 장르는 `work/job.json`의 genre(lol · drama)다.
   - 분석 결과가 없으면 analyzer 로 먼저 분석한다 (실행 방법은 analyzer `CLAUDE.md`).
   - `work/`만 있고 analyzer.json 이 없거나 옛 버전이면 다시 묶는다 (단계를 다시 돌리지 않음, 자세히는 rebundle):
     ```
     docker compose exec analyzer python -c "from pathlib import Path; from pipeline.stages import write_bundle; print(write_bundle(Path('outputs/<이름>')))"
     ```
2. **헤더가 없으면 만든다** (영상은 읽지 않아 몇 초).
   - LoL 경기 정보 (op.gg 경기 번호 · 세트):
     ```
     docker compose exec analyzer python -m pipeline /data/<영상 파일> --only header --genre lol --context '{"match": 32706, "set": 2}'
     ```
   - 드라마 작품·출연진 (TMDB, 키는 `video-api/.env`의 `TMDB_ACCESS_TOKEN`):
     ```
     docker compose exec analyzer python -m pipeline /data/<영상 파일> --only header --genre drama --context '{"tmdb_query": "100일의 거짓말", "episode": 1}'
     ```
3. **등록.**
   ```
   docker compose exec api python manage.py import_outputs lck_final_1080 --title "LCK 결승 1세트" --lang ko --match 32655 --set 1
   ```
   - `--lang`: 해설·대사 언어 `ko` | `en` (기본 `ko`)
   - `--match`·`--set`: LoL 만. op.gg 경기 번호와 세트를 기록해 두고, 화면에서 "경기 정보" 단계를 다시 돌릴 때 analyzer 에 넘긴다
   - `--title`을 안 주면 폴더 이름을 쓴다
   - `--video`: 원본 영상 파일 이름. 구간만 분석한 폴더(`<영상>_900-1500s`)처럼 폴더 이름으로 원본을 알 수 없을 때 줘야 화면에서 재생된다
   - 처음 넣는 영상의 장르는 analyzer.json 장르를 따른다. 드라마면 show.json 으로 출연진(Cast), faces.json 으로 얼굴이 채워진다
   - analyzer.json 이 옛 형식이면 오류로 멈춘다 ("지원하지 않는 analyzer.json"). 1번의 다시 묶기를 한다
4. **확인.** LoL 은 `curl -s localhost:8002/games/<id>` 의 `match` 에 팀·선수·챔피언이, 드라마는 `curl -s localhost:8002/games/<id>/characters` 의 `tmdb`·`cast`가 보이는지, 화면 http://localhost:8000 에 나오는지 본다. `stages`에 `failed`가 있으면 `error`에 이유가 있다 (op.gg · TMDB · LLM 을 못 씀).

## 알아 둘 것

- 사용자가 경기 번호 · 세트 · 작품 이름 · 회차 · 언어를 말하지 않았으면 묻는다. 짐작해서 넣지 않는다.
- op.gg 코드는 analyzer `pipeline/header/`, TMDB 코드는 analyzer `pipeline/drama/header.py`에만 둔다. api 에 외부 데이터를 부르는 코드를 넣지 않는다.
- 화면의 "영상 올리기"(`POST /games`)는 장르별 정보를 주면 header 부터 분석까지 한 번에 한다. 이 스킬은 CLI 로 이미 만든 결과를 넣을 때 쓴다.
- 같은 폴더를 다시 넣으면 그 영상의 분석 결과(`Video.results` = analyzer.json)가 새로 덮인다. 대사 검수·컷 검수는 따로 저장돼 남는다. op.gg 를 못 받았으면(`header.context`가 비어 있음) 이전 경기 정보를 둔다. 드라마 등장인물(faces.json)이 바뀌었으면 얼굴 매칭을 새로 만든다 (옆 파일이 없는 폴더면 그 칸은 그대로).
