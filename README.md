# Timebox

타임박싱 일일 플래너. **모노레포** 구조 — 웹(PC)과 모바일(iOS/Android 네이티브)을 분리 관리하고, 플랫폼 무관 로직만 공유한다.

```
timebox/
├─ apps/web/         # React + Vite (PC 웹). Vercel 배포.
├─ apps/mobile/      # Expo React Native (iOS+Android). ※ Phase 2에서 추가
└─ packages/shared/  # Supabase·인증·타임박스 데이터 연산·테마 팔레트 (웹/모바일 공유)
```

## 개발

npm workspaces. node는 mise로 관리(이 머신).

```bash
npm install          # 루트에서 1회 (모든 워크스페이스 설치)
npm run dev          # 웹 dev 서버 (= apps/web)
npm run build        # 웹 프로덕션 빌드
```

개별 워크스페이스 직접 실행:

```bash
npm run dev --workspace @timebox/web
```

## 배포 메모

- 웹: Vercel. **Root Directory를 `apps/web`로** 설정해야 함 (모노레포 전환 후 변경 필요).
- 환경변수: `apps/web/.env.local` 에 `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`.

## 브랜치

- `main` — 웹 (모노레포 전환 진행 중: `feat/monorepo`)
- `feat/android-capacitor` — 이전 Capacitor 시도 (참고용 보존, RN으로 대체 예정)
