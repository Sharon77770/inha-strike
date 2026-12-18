# Ten-X

인하대학교 볼링동아리를 위한 프론트엔드 목업입니다. 홍보, 가입 안내, 모임 일정과 참여 신청, 로그인과 회원가입, 랭킹, 게시판을 제공합니다.

## 실행

정적 서버로 프로젝트 디렉터리를 제공하면 됩니다.

```sh
python3 -m http.server 4173
```

브라우저에서 `http://localhost:4173`을 엽니다. Node.js 환경에서는 `npm install` 후 `npm start`로 실행할 수도 있습니다.

## 목업 데이터

회원, 게시글과 예시 모임 참여 상태는 브라우저의 localStorage에 저장됩니다. 모임 일정과 가입 안내는 체험용 예시이며 실제 신청이 접수되지 않습니다. 실제 인증이나 서버와의 데이터 공유는 구현되어 있지 않습니다. 화면에 표시되는 동아리 정보와 기록은 예시입니다.

## 프로젝트 문서와 작업 지침

구현 및 데이터 흐름은 [아키텍처 문서](docs/architecture/architecture.md), [화면 흐름](docs/architecture/flow.md), [저장 데이터](docs/database/schema.md)를 참고하세요. 에이전트 지침은 [AGENTS.md](AGENTS.md)와 `.codex/ai_rule_developer/`에 있습니다. 이 규칙은 `codex-rule-maker`로 생성한 뒤 프로젝트에 맞게 조정했습니다.

브라우저는 `app.js`를 직접 실행하므로 `app.ts`를 수정하면 `app.js`도 동기화해야 합니다. 현재 `app.ts`의 타입 검사는 비활성화되어 있습니다.

화면은 흑백 기반 반응형 디자인을 사용합니다. 모바일에서는 상단 메뉴 버튼으로 내비게이션을 열 수 있습니다.
