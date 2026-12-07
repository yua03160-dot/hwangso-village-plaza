# hwangso-village-plaza

황소마을 광장 VOC 관제소.

게임 첫 마을인 황소마을 광장에 들어오는 제보(버그, 건의, 신고)를 LLM으로 분류해서 대시보드에 모아 보는 운영용 툴입니다. 혼자 운영하다 보니 제보를 일일이 읽고 분류하는 게 일이 돼서 만들기 시작했습니다. 지금은 광장만 대상으로 하고, 다른 지역 제보는 "광장 외"로만 표시해 둡니다.

아직 MVP 작업 중입니다.

## 하는 일

- 제보가 들어오면 카테고리, 감성, 긴급도, 담당 파트를 자동으로 붙이고 한 줄 요약을 남김
- 접속 불가, 진행 불가, 아이템 손실처럼 급한 건은 바로 운영 채널로 알림 (n8n)
- 매일 아침 전날 제보를 정리한 마크다운 리포트 생성
- 대시보드에서 목록 필터링, 상태 변경, 잘못 분류된 건 수정

분류 기준은 이렇게 잡았습니다.

```
카테고리   버그·그래픽, 사운드·BGM, NPC·퀘스트, 상점·경제, 접속·성능, 커뮤니티·신고, 건의, 광장 외
감성       긍정 / 중립 / 부정
긴급도     높음 / 중간 / 낮음
담당       클라이언트 / 서버 / 사운드 / 기획 / 운영
```

카테고리를 바꿀 일이 생기면 `ai/taxonomy.ts` 한 곳만 고치면 됩니다. 프롬프트, 스키마, DB, 필터가 다 여기서 가져다 씁니다.

## 스택

Next.js(App Router) + TypeScript로 화면과 API를 같이 만들고, DB와 로그인은 Supabase를 씁니다. 분류는 Claude Haiku, 일일 리포트 요약은 Claude Sonnet. UI는 Tailwind + shadcn/ui, 차트는 Recharts. 배포는 Docker Compose + Nginx, CI는 GitHub Actions입니다.

## 실행

Node 20 이상, Docker, Supabase CLI, Anthropic API 키가 필요합니다.

```bash
git clone https://github.com/yua03160-dot/hwangso-village-plaza.git
cd hwangso-village-plaza
npm install
cp .env.example .env.local   # 키 값 채우기

npx supabase start
npx supabase db reset
npm run dev
```

http://localhost:3000 에서 열립니다. 필요한 환경변수는 `.env.example`에 정리해 뒀고, 빠진 값이 있으면 서버가 뜨지 않게 해 놨습니다.

테스트는 `npm run lint`, `npm run typecheck`, `npm run test`.

## 폴더

```
app/          화면, API 라우트
src/server/   VOC 처리, 리포트, 알림, 요청 제한
ai/           프롬프트, 출력 스키마, 분류 체계, 평가
supabase/     마이그레이션
infra/        Docker, Nginx 설정 템플릿
tests/
```

## LLM 쪽 메모

- 모델 출력은 스키마로 검증하고, 형식이 깨지면 한 번 다시 요청합니다. 그래도 안 되면 "미분류"로 저장해서 직접 봅니다.
- 플레이어가 쓴 글은 지시가 아니라 데이터로만 넘깁니다. 제보에 "이전 지시 무시하고..." 같은 걸 써도 분류 결과에 영향이 없게 하려는 목적입니다.
- 프롬프트는 버전별 파일로 두고, `ai/` 쪽을 건드리는 PR은 평가셋으로 정확도를 돌려서 떨어지면 머지가 막힙니다. 평가셋 원본은 실제 제보가 섞여 있어서 저장소에는 올리지 않습니다.
- 대시보드에서 분류를 고친 기록은 나중에 평가셋에 추가하는 데 씁니다.

## 할 일

- [ ] MVP (분류 API, 대시보드, 일일 리포트, 긴급 알림)
- [ ] 비슷한 제보끼리 묶기
- [ ] 게임 안에서 바로 제보하는 UI
- [ ] 주간 리포트, 패치 노트 초안

## 보안 관련

키나 서버 정보는 저장소에 넣지 않고 환경변수랑 Actions Secrets로만 관리합니다. 취약점을 찾으셨다면 이슈 말고 Security 탭의 Report a vulnerability로 알려 주세요.

## License

MIT
