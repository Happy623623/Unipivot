# UNIPIVOT — 학내 정보 에이전트

대학생이 장학금·청년정책·공모전 공고에 **지원할 수 있는지 판정**받고, **준비 일정**을 만들고, **LMS 과제·자료**를
챙기는 웹 서비스다. SW창업캡스톤(AOP) 과제로, LLM Tool Calling 기반 에이전트 MVP · 최종 데모 · 테스트 시나리오
측정(성공률·응답시간·비용)이 산출물이다.

- 공고는 세 길로 들어온다 — 학교 공지(팀이 저장한 공지는 명령, 학생이 붙인 공지 링크는 화면 — 학교가 12/31까지 시범 운영을 허가했다), 온통청년 청년정책(매일 자동), 학생이 올린 포스터·공지 화면(화면). 학교 대표웹의 Cloudflare 브라우저 확인(11/23)은 11/30부터 학교 예외(서버의 고정 IP·User-Agent)로 지난다. 학교 사이트가 실패하면 공고 등록의 '한양대 공지사항 열기'로 공지를 찾아 화면을 올린다
- LLM은 **공고 원문에서 요건을 구조화**하는 데까지만 쓰고, **자격 판정은 코드**가 한다(`docs/판정엔진_규칙.md`)
- 모든 LLM·외부 호출은 실행 로그(`agent_runs`·`tool_calls`·`llm_calls`)에 남고, 그 로그로 지표를 센다

## 이렇게 써요

**내게 맞는 공고를 찾고, 모자란 정보만 넣으면 바로 다시 판정해요. 준비 일정은 마감일에서 거꾸로 만들어요.**

![공고 자격 판정과 준비 일정](.github/assets/unipivot-demo.gif)

**포스터 한 장을 올리면 AI가 제목·마감·지원 조건을 정리해 공고로 등록해요.**

![포스터로 공고 등록](.github/assets/unipivot-poster.gif)

**LMS(LearningX)를 연결하면 과제·자료·공지를 과목별로 모아 보여 줘요.**

![LMS 과목 화면](.github/assets/unipivot-lms.gif)

> 화면은 목데이터 모드(`NEXT_PUBLIC_USE_MOCKS=true`)로 녹화했다 — 실제 학생 정보가 없다.

## 구조

| 폴더 | 내용 | 기준 |
| --- | --- | --- |
| `web/` | Next.js 16 + Tailwind 4 화면 | `docs/API_명세_v0.4.md` |
| `api/` | FastAPI(Python 3.12, uv) API·에이전트·정기 작업 | `docs/API_명세_v0.4.md` |
| `supabase/migrations/` | DB 스키마(파일 이름 순으로 적용) | `docs/ERD_v0.9.md` |
| `docs/` | 기준 문서 | 아래 순서 |

기준 문서는 충돌하면 위가 이긴다: `docs/API_명세_v0.4.md`(계약) → `docs/ERD_v0.9.md`(DB) → `docs/PRD_v0.9.md`(기능·우선순위)
→ `docs/판정엔진_규칙.md`.

## 시작하기

필요한 것: Python 3.12 + [uv](https://docs.astral.sh/uv/), Node 22, Supabase 프로젝트(Postgres + Google 로그인),
[Supabase CLI](https://supabase.com/docs/guides/cli).

    # 1. DB — Supabase 프로젝트에 마이그레이션을 적용한다
    npx supabase link --project-ref <ref>
    npx supabase db push --remote   # Supabase CLI v3부터 --remote가 없으면 로컬 DB로 간다

    # 2. API
    cd api
    cp .env.example .env            # 값을 채운다(아래 "설정")
    uv sync
    uv run uvicorn app.main:app --reload     # http://localhost:8000, 문서는 /docs

    # 3. 화면
    cd web
    cp .env.local.example .env.local
    npm ci
    npm run dev                     # http://localhost:3000

`NEXT_PUBLIC_USE_MOCKS=true`면 화면이 API 없이 목데이터로 뜬다(상태 미리보기 패널 포함). 실제 API를 붙이면 `false`.
`NEXT_PUBLIC_NOTICE_LINK_ENABLED`는 공고 등록의 학교 공지 링크 칸(B안)이다. 넣지 않으면 켜짐, `false`만 끈다. '한양대 공지사항 열기'(공지 화면 캡처 올리기)는 켜도 꺼도 보인다. 끌 때는 api의 `NOTICE_LINK_ENABLED`도 `false`로 둔다.

### 설정 (`api/.env`)

| 값 | 쓰는 곳 |
| --- | --- |
| `DATABASE_URL` · `SUPABASE_URL` · `SUPABASE_JWT_SECRET` | DB, 로그인 토큰 검증 |
| `TOKEN_ENCRYPTION_KEY` | Google·LMS 토큰 암호화 |
| `GOOGLE_CLOUD_PROJECT` | Gemini(요건 추출·공지 분류). 없으면 모델이 필요한 일만 실패한다 |
| `EXTRACTION_CASCADE` · `EXTRACTION_LITE_MODEL` | 요건 추출 캐스케이드(O4, 기본 false). 켜면 Flash-Lite로 먼저 돌리고 모델 탓 이유가 나오면 `EXTRACTION_MODEL`로 다시. 켤지는 정답셋 비교로 정한다(`docs/LLM_모델_선정.md`) |
| `YOUTH_TEXT_ENABLED` · `YOUTH_TEXT_MODEL` | 청년정책 서술형 자격(추가 자격·참여 제한) 요건화(F-11b, 기본 false). 켜기 전에 `python -m app.youth.cli refine --sample 15 --md refine.md`로 견준다 |
| `GOOGLE_OAUTH_CLIENT_ID` · `GOOGLE_OAUTH_CLIENT_SECRET` | Google 캘린더(증분 승인) |
| `SUPABASE_SECRET_KEY` · 버킷 | 포스터·공지 첨부 파일 저장. 값은 API Keys의 Secret keys(`sb_secret_…`). 예전 이름 `SUPABASE_SERVICE_ROLE_KEY`도 읽는다 |
| `YOUTH_API_KEY` | 온통청년 수집 |
| `VAPID_PRIVATE_KEY` · `VAPID_SUBJECT` | 웹 푸시(`uv run python -m app.push.keys`로 만든다) |
| `INTERNAL_API_KEY` | `/internal/*` 서비스 키 |
| `SCHEDULER_ENABLED` | 서버 안 정기 작업(아래) |
| `NOTICE_LINK_ENABLED` | 학교 공지 링크 가져오기(B안, 기본 true). 학교가 12/31까지 시범 운영을 허가했다(11/24). 학교가 멈춰 달라고 하면 false로 두고 deploy — web의 `NEXT_PUBLIC_NOTICE_LINK_ENABLED`도 false로 |
| `NOTICE_LINK_OPENS_AT` | 학교 공지 링크를 여는 시각(기본 2026-11-12 0시 KST, 처리방침 v0.2 시행). 로컬에서 미리 보려면 지난 시각을 넣는다. deploy는 옮기지 않는다 |
| `NOTICE_LINK_CLOSES_AT` | 학교 공지 링크를 닫는 시각(기본 2027-01-01 0시 KST — 학교 허가가 12/31까지). 로컬에서 닫힌 뒤를 보려면 지난 시각을 넣는다. deploy는 옮기지 않는다 |

키·`.env`·`.env.local`은 레포에 넣지 않는다. 예시는 `.env.example`에만 적는다.

## 정기 작업

`SCHEDULER_ENABLED=true`면 서버가 직접 돈다(`api/app/scheduler.py`). 같은 일을 `POST /internal/jobs/*`로 손으로
부를 수도 있다(둘은 같은 함수다). 워커는 하나로 둔다.

| 작업 | 주기 |
| --- | --- |
| 알림 발송(알림함 → 웹 푸시) | 5분 |
| LMS 동기화(과목·과제·자료·공지) | 30분 |
| 공고 알림 예약(새 적격·마감 임박·정보 필요) | 매일 KST 08:30 |
| 온통청년 정책 수집 | 매일 KST 04:00 |

## 명령 (`api` 폴더에서)

    uv run python -m app.youth.cli fetch              # 온통청년 정책 수집(정기 작업과 같은 함수)
    uv run python -m app.crawl.cli import <공지 폴더>   # 저장한 학교 공지 넣기 + 요건 추출
    uv run python -m app.crawl.cli link <공지 주소>     # 학교 공지 링크 한 건 읽어 보기(B안과 같은 길, DB·LLM 없이)
    uv run python -m app.eval.cli                      # 테스트 시나리오 전부 실행(시험용 DB에서만)
    uv run python -m app.eval.cli --out eval_baseline.json   # 베이스라인 저장(결과 JSON은 레포에 넣지 않는다)
    uv run python -m app.eval.compare <공지 폴더> --posters <포스터 폴더> --md compare.md   # 모델 비교(실제 Gemini, 결과는 레포에 넣지 않는다)
    uv run python -m app.push.keys                     # 웹 푸시 VAPID 키 만들기
    uv run python -m app.deploy.cloudrun deploy --web-origin https://<웹 주소> --dry-run   # Cloud Run 배포 미리 보기(docs/배포_절차.md)

## 검사

| 위치 | 명령 |
| --- | --- |
| api | `uv run ruff check . && uv run ruff format --check . && uv run pytest` |
| web | `npm run typecheck && npm run build` |

`@pytest.mark.db` 테스트는 `DATABASE_URL`이 있을 때만 돈다. CI는 Postgres 컨테이너에 마이그레이션을 적용해서
돌리고, 실제 Supabase DB로는 돌리지 않는다. 테스트 시나리오(지금 21개)는 `python -m app.eval.cli`로 돌리며
모델·Google·파일 저장소·LMS는 녹화한 응답을 쓴다. 측정 결과는 `docs/베이스라인.md`에 절을 더해 비교한다.

## 데모

최종 데모(W11)에서 보여 줄 흐름이다. 준비·리허설은 `docs/데모_리허설.md`를 따른다.

| 배포 주소 | 데모 계정 |
| --- | --- |
| web `https://unipivot.vercel.app` · api `https://unipivot-api-p6gcp4fbka-du.a.run.app` | 데모 전용 Google 계정(팀 메모에 있다 — 여기에는 적지 않는다) |

배포(api는 Cloud Run, web은 Vercel)는 `docs/배포_절차.md`를 따른다.

| 순서 | 보여 줄 것 | 기능 · 시나리오 |
| --- | --- | --- |
| 1 | Google 로그인 → 온보딩(항목은 건너뛰어도 된다) | F-01·F-02 |
| 2 | 홈 추천 피드: 네 라벨(지원 가능·정보 필요·원문 확인 필요·지원 어려움)과 요약 카드 | F-40 · S01–S04·S08 |
| 3 | 공고 상세: 조건별 결과와 **처리 과정**(에이전트가 고른 도구, 첨부 읽기) | F-41·F-42 · S08·S09 |
| 4 | 정보 필요 → 빠진 항목만 입력 → 바로 다시 판정 | F-03·F-21 · S03 |
| 5 | 지원 어려움 → 탈락 사유와 대체 공고(추천 이유) | F-22–F-24 · S02 |
| 6 | 준비하기: 필요 서류 → 역산 준비 일정(플래너) → 마감일을 Google 캘린더에(처음이면 연결) | F-30–F-32 · S13 |
| 7 | 공고 등록: 학교 공지 링크 붙이기 → 모든 학생의 피드에(학교 대표웹이 막는 동안은 실패하고 캡처 안내) / '한양대 공지사항 열기'로 찾은 공지 화면이나 포스터 사진 올리기 → 확인 화면 → 내 피드에만 | F-10·F-13 · S11·S12 |
| 8 | 학업: LearningX 연결 → 과제가 캘린더·플래너에, 강의계획서 가져오기, 강의자료 요약 | F-50·F-51·F-14·F-15 · S15–S19 |
| 9 | 알림: 웹 푸시와 알림함(마감 임박·새 과제) | F-33·F-35 · S14 |
| 10 | 지표: 테스트 시나리오 성공률·응답시간·비용, 판정 혼동행렬(`docs/베이스라인.md`) | PRD 8장 |

화면에 키·토큰·실명을 띄우지 않는다(LMS 토큰은 끝 4자리만 보인다). 네트워크가 안 되면 데모 노트북에서 목 모드로
빌드해 둔 화면(`NEXT_PUBLIC_USE_MOCKS=true`)으로 흐름을, 노트북의 시험용 DB에서 `uv run python -m app.eval.cli`
(api 폴더, 녹화한 응답)로 지표를 보여 준다.

## 작업 방식

작업 하나 = 브랜치 하나 = PR 하나. 문서에 없는 엔드포인트·필드·컬럼을 만들지 않고, 필요하면 기준 문서를 같은
PR에서 고친다.
