---
name: rebundle
description: 분석 단계를 다시 돌리지 않고 analyzer 결과 폴더의 analyzer.json(드라마는 옆 파일 show · faces · cuts · highlights · run.json 도)을 work/ 단계 결과로 다시 만들고, 이미 등록한 영상을 api DB 에 다시 저장한 뒤 엔드포인트 · 화면으로 확인한다. analyzer bundle 코드 · schema_version 을 바꾼 뒤 "다시 묶어 줘", "1화 16화 새 구조로 바꿔 줘", "옛 형식이라 화면에 안 나와", "DB 에도 다시 넣어 줘" 처럼 쓴다. 단계 분석 실행이나 처음 등록(import-game)에는 쓰지 않는다.
---

# rebundle — 결과 다시 묶기 + DB 다시 저장

analyzer.json 은 `outputs/<이름>/work/*.json`(단계 결과)을 묶은 것이라, 묶는 코드(`pipeline/game/bundle.py` · `pipeline/drama/bundle.py`)를 바꾼 뒤에는
**단계를 다시 돌리지 않고** 묶기만 다시 하면 된다 (영상당 몇 초, LLM · 모델 안 부름). compose 가 떠 있어야 하고, 명령은 `video-api` 폴더에서 실행한다.

## 순서

1. **대상 고르기.** 결과 폴더와 장르(`work/job.json`)를 본다.
   ```
   for d in ../video-analyzer/outputs/*/; do [ -f "$d/work/job.json" ] && echo "$(basename $d) $(python3 -c "import json,sys;print(json.load(open(sys.argv[1]))['genre'])" $d/work/job.json)"; done
   ```
   등록된 영상: `docker compose exec -T api python manage.py shell -c "from domain.common.models import Video; [print(v.id, v.genre, v.work_name, (v.results or {}).get('schema_version')) for v in Video.objects.all()]"`
2. **다시 묶기** (장르는 `work/job.json`, 드라마는 옆 파일 5개도 같이 씀).
   ```
   docker compose exec -T analyzer python -c "
   from pathlib import Path
   from pipeline.stages import write_bundle
   for n in ['<이름1>', '<이름2>']: print(write_bundle(Path('/app/outputs') / n))"
   ```
3. **DB 다시 저장** (등록된 영상만. 대사 · 컷 검수, 사람이 고친 얼굴 매칭은 남는다).
   ```
   docker compose exec -T api python manage.py shell -c "
   from domain.common.models import Video
   from domain.common.outputs import folder, save_video
   for v in Video.objects.filter(work_name__in=['<이름1>', '<이름2>']):
       s = save_video(folder(v.work_name), v.work_name, v.title, v.language, video_name=v.video_name)
       print(s.id, s.results.get('schema_version'), len(s.transitions), [x['stage'] + ':' + x['status'] for x in s.run_log])"
   ```
   처음 넣는 결과면 이 스킬 대신 import-game.
4. **확인** — 상태 코드만 본다 (본문을 통째로 출력하지 않는다).
   ```
   for u in games/<id> games/<id>/lines games/<id>/events games/<id>/cuts/reviews games/<id>/characters; do printf "%s " $u; curl -s -o /dev/null -w "%{http_code}\n" localhost:8002/$u; done
   for t in lines cuts shorts make characters json; do printf "%s " $t; curl -s -o /dev/null -w "%{http_code}\n" "localhost:8000/videos/<id>/?tab=$t"; done
   ```
   LoL 은 characters 탭이 없다 (400). 404 는 그 단계 결과가 아직 없다는 뜻.

## 구조만 보기

analyzer.json 은 LoL 이 1MB 를 넘는다. 내용을 보여 달라면 파일을 통째로 읽지 말고 키 · 크기만 요약한다.
```
python3 -c "
import json,sys; d=json.load(open(sys.argv[1])); h=d['header']
print(d['schema_version'], len(json.dumps(d))//1024, 'KB')
for k,v in h.items(): print(' header.'+k, len(json.dumps(v,ensure_ascii=False))//1024, 'KB', list(v)[:8] if isinstance(v,dict) else '')
c=d['segments'][0]; c=(c.get('children') or [c])[0] if c['type']=='phase' else c
print(' cut', list(c['fields'])); print(' line', list(((c.get('children') or [{}])[0]).get('fields') or {}))
" ../video-analyzer/outputs/<이름>/analyzer.json
```

## 알아 둘 것

- api 는 schema_version 앞자리(`domain/common/bundle.py` `SUPPORTED`, LoL 2 · 드라마 3)가 다르면 저장하지 않는다. 앞자리를 바꿨으면 api 쪽도 같이 고친다
- 드라마 옆 파일이 없는 폴더(3.4.0 이하 · 묶기 전에 꺼진 작업)를 다시 저장해도 api 는 그 칸(얼굴 · 추천 장면 · 출연진)을 건드리지 않는다. 새 구조로 바꾸려면 2번부터
- 묶는 코드만 바꾼 경우 vlm · highlights 의 LLM 을 다시 부를 필요가 없다. 단계를 다시 돌리자고 하지 않는다 (돈이 드는 단계는 먼저 사용자에게 묻는다)
