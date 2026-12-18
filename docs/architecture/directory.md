# 파일 구조

- `index.html`: 앱 진입점과 스타일·스크립트 로드.
- `app.ts`: 화면, 상태, 목업 데이터와 이벤트 처리 원본.
- `app.js`: 브라우저가 직접 실행하는 `app.ts`의 대응 파일. 두 파일은 수동으로 동기화한다.
- `style.css`: 반응형 스타일, 흑백 테마와 화면 전환 애니메이션. 기존 테마 위에 후속 스타일이 덮어쓰는 구조다.
- `assets/`: 첫 화면 및 소개 이미지.
- `package.json`, `tsconfig.json`: Vite와 TypeScript 설정.
- `AGENTS.md`, `.codex/`: 에이전트 작업 지침과 규칙.
- `docs/`: 현재 구현과 데이터 계약 문서.
