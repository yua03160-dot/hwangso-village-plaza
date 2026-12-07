# 황소마을 광장 VOC 관제소

3D RPG의 시작 거점인 **황소마을 광장**에서 들어오는 플레이어 피드백(버그 제보, 건의, 신고)을 LLM이 자동으로 분류합니다. 긴급한 건은 즉시 운영자에게 알리고, 매일 동향 리포트를 만드는 운영 전용 관제 서비스입니다.

> 상태: MVP 개발 중

## 주요 기능 (MVP)

| 기능 | 설명 |
| --- | --- |
| 웹 대시보드 | 오늘/7일 VOC 지표, 카테고리·긴급도 분포, 감성 추이, VOC 목록·상세·상태 관리 |
| VOC 입력 & 분류 API | 플레이어 텍스트 → LLM 분류(카테고리/감성/긴급도/담당 파트) + 한 줄 요약 |
| 일일 리포트 | 매일 전일 VOC 요약을 마크다운으로 생성, 대시보드에서 복사 |
| 자동화 연동 | 긴급도 `높음` 발생 시 Webhook으로 운영 채널 알림 |

### 분류 체계 (광장 전용)

| 항목 | 값 |
| --- | --- |
| 카테고리 | 버그·그래픽 / 사운드·BGM / NPC·퀘스트 / 상점·경제 / 접속·성능 / 커뮤니티·신고 / 건의 / 광장 외 |
| 감성 | 긍정 / 중립 / 부정 |
| 긴급도 | 높음 / 중간 / 낮음 |
| 담당 파트 | 클라이언트 / 서버 / 사운드 / 기획 / 운영 |

긴급도 `높음` 기준: 접속 불가, 진행 불가, 아이템·재화 손실, 결제 관련, 악성 유저 신고 다수.

분류 체계의 단일 출처는 `ai/taxonomy.ts`입니다. 프롬프트, 스키마, DB enum, 대시보드 필터가 모두 이 파일을 참조합니다.

## 기술 스택

| 영역 | 스택 |
| --- | --- |
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS, shadcn/ui, Recharts, TanStack Query |
| Backend & AI | Next.js Route Handlers, Anthropic TypeScript SDK (Claude Haiku 분류 / Claude Sonnet 리포트), Zod |
| Database & Auth | Supabase (PostgreSQL, Auth, RLS) |
| Automation | n8n (self-hosted) |
| Infra & DevOps | Docker Compose, Nginx, GitHub Actions |
| AI Harness | 버전 관리 프롬프트, 구조화 출력 검증, promptfoo 회귀 평가, LLM 호출 비용·지연 기록 |

## 아키텍처

```text
[게임 클라이언트 / 대시보드]
        │
        ▼
[Next.js API] ──► [LLM 분류] ──► 스키마 검증 (실패 시 재시도 → '미분류')
        │
        ├──► [PostgreSQL]
        │
        └──► (긴급도 높음) [n8n] ──► 운영 채널 알림

[스케줄러] ──► [LLM 요약] ──► 일일 리포트 저장 + 알림
```

## 폴더 구조

```text
hwangso-village-plaza/
├─ app/                    # Next.js App Router (화면 + API 진입점)
├─ src/
│  ├─ components/
│  ├─ server/              # voc/, report/, notify/, security/
│  ├─ lib/
│  └─ types/
├─ ai/                     # AI Harness
│  ├─ prompts/
│  ├─ schemas/
│  ├─ taxonomy.ts          # 분류 체계 단일 출처
│  └─ evals/               # promptfoo 설정 (골든셋 원본은 저장소 외부 관리)
├─ supabase/               # migrations/
├─ infra/                  # docker/, docker-compose.yml, nginx/ (템플릿)
├─ tests/
└─ .github/workflows/
```

## 시작하기

### 요구 사항

- Node.js 20 이상, npm
- Docker, Docker Compose
- Supabase CLI (로컬 개발용)
- Anthropic API Key

### 로컬 실행

```bash
git clone https://github.com/yua03160-dot/hwangso-village-plaza.git
cd hwangso-village-plaza
npm install

cp .env.example .env.local      # 값은 직접 채우세요. 이 파일은 커밋되지 않습니다.

npx supabase start
npx supabase db reset

npm run dev                     # http://localhost:3000
```

### 환경변수

필요한 변수 목록과 설명은 `.env.example`을 참고하세요. 모든 환경변수는 서버 기동 시 스키마로 검증하며, 누락 시 서버가 기동되지 않습니다.

## API 개요

| 리소스 | 설명 |
| --- | --- |
| VOC | 입력 + 자동 분류, 목록 조회, 상태·분류 수정 |
| 리포트 | 일일 리포트 조회 |
| Health | 헬스 체크 |

모든 API는 인증이 필요합니다(헬스 체크 제외). 상세 명세는 내부 문서로 관리합니다.

### 분류 응답 예시

```json
{
  "category": "버그·그래픽",
  "sentiment": "부정",
  "urgency": "높음",
  "team": "클라이언트",
  "summary": "포털 이용 시 캐릭터 지형 끼임으로 진행 불가",
  "status": "접수"
}
```

## AI Harness

- **프롬프트 버전 관리**: 프롬프트를 버전별 파일로 관리하고, 호출마다 사용 버전을 기록합니다.
- **구조화 출력 검증**: 스키마 검증에 실패하면 재시도하고, 그래도 실패하면 `미분류`로 저장해 운영자가 수동으로 분류합니다.
- **프롬프트 인젝션 대응**: 플레이어 입력은 데이터로만 취급하며, 분류 호출에는 도구 권한을 주지 않습니다.
- **회귀 평가**: `ai/` 변경이 포함된 PR에서 골든셋 평가를 실행하고, 기준치 미달 시 PR을 차단합니다.

## 테스트

```bash
npm run lint
npm run typecheck
npm run test
```

## 배포

`main` 브랜치에 머지하면 GitHub Actions가 테스트와 Docker 이미지 빌드, 배포를 실행합니다. 배포 대상과 접속 정보는 GitHub Actions Secrets로만 관리합니다.

## 보안

- 키, 토큰, 접속 정보는 저장소에 커밋하지 않습니다. `.env*`는 `.gitignore` 대상입니다(`.env.example` 제외).
- 운영자 외 VOC 조회·수정은 DB 권한 정책(RLS)으로 차단합니다.
- 제출 API에는 요청 빈도 제한을 적용합니다.
- 로그에 플레이어 원문과 개인정보를 남기지 않습니다.

취약점을 발견하셨다면 공개 이슈 대신 GitHub의 **Security → Report a vulnerability**로 비공개 제보해 주세요.

## 로드맵

- [ ] MVP: 입력·분류 API, 대시보드, 일일 리포트, 긴급 알림
- [ ] 유사 VOC 자동 묶음
- [ ] 게임 클라이언트 내 제보 UI 연동
- [ ] 주간 리포트 및 패치 노트 초안 생성

## 라이선스

TBD
