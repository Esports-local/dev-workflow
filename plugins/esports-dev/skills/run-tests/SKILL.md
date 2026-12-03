---
name: run-tests
description: video 세 레포(video-analyzer · video-api · video-ui) 테스트를 docker compose 컨테이너 안에서 돌리고 실패만 짧게 본다 — analyzer 는 unittest(pytest 없음), api · ui 는 manage.py test, 모듈 하나만 돌리기, 마이그레이션 누락 확인. "테스트 돌려 줘", "세 레포 다 통과하는지 봐 줘", "api 테스트만 다시", "고친 거 테스트 깨졌나 확인" 처럼 이미 있는 테스트를 실행·확인할 때 사용한다. 테스트를 새로 쓰거나 CI 설정을 바꾸는 데는 쓰지 않는다.
---

# run-tests — 세 레포 테스트 돌리기

compose 가 떠 있어야 한다 (안 떠 있으면 local-up). 명령은 `video-api` 폴더에서 실행한다 (compose 파일이 거기 있다).
테스트는 컨테이너 안에서만 돈다. 맥에는 numpy · Django 같은 패키지가 없어 바로 `python3 -m …` 하면 실패한다.

## 명령

출력이 길어서 실패 · 합계만 거른다 (`| grep …`). 실패가 있으면 그 테스트만 다시 돌려 전체 traceback 을 본다.

```
F='^(ERROR|FAIL):|^Ran |^OK|FAILED'
docker compose exec -T analyzer python -m unittest discover -s tests -t . 2>&1 | grep -E -A12 "$F"
docker compose exec -T api python manage.py test 2>&1 | grep -E -A12 "$F"
docker compose exec -T ui python manage.py test 2>&1 | grep -E -A12 "$F"
```

- **analyzer 는 pytest 가 없다.** `python -m pytest` 대신 위 unittest 명령. 모듈 하나: `python -m unittest tests.test_drama_bundle`
- api · ui 모듈 하나: `python manage.py test tests.test_drama` (클래스 · 메서드까지 `tests.test_drama.CharactersTest.test_review`)
- 고친 레포만 먼저 돌리고, analyzer.json 모양 · api 응답을 바꿨으면 세 레포 다 돌린다 (api 테스트 픽스처 `tests/bundles.py`, ui `tests/test_cut_source.py` 가 그 모양을 흉내 낸다)
- api 모델을 바꿨으면 마이그레이션 누락도 본다: `docker compose exec -T api python manage.py makemigrations --check --dry-run`

## 알아 둘 것

- 테스트는 외부를 부르지 않는다: api 는 analyzer `GET /genres` 를 `tests/runner.py` 가 가짜로 바꾸고 sqlite 테스트 DB 를 쓴다. analyzer 의 Gemini · pyannote · TMDB 는 가짜 객체로 바꾼다. 테스트가 돈 · 토큰을 쓰지 않는다
- "voice: 목소리 지문을 못 뽑음: HF_TOKEN 이 없습니다" 같은 줄은 일부러 실패시키는 테스트의 로그라 실패가 아니다. `OK` · `FAILED (…)` 줄로 판단한다
- 결과는 레포마다 통과 수 / 실패 수로 알리고, 실패는 테스트 이름과 원인 한 줄씩. 고치기 전에 테스트가 옛 모양을 기대한 것인지(테스트를 고침) 코드가 틀린 것인지 구분해서 말한다
