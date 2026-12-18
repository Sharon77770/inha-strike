# 저장 데이터

실제 데이터베이스는 없다. 브라우저 localStorage의 `strike_user`는 `{name, email}` 또는 null, `strike_posts`는 `{id, category, title, author, date, views, content}` 객체 배열이다. 값은 브라우저와 사이트 출처에 종속되며 사용자가 수정하거나 삭제할 수 있다. 비밀번호는 저장하거나 검증하지 않는다.

`strike_members`에는 이메일별 표시 이름, `strike_profiles`에는 프로필 키별 이름·사진 데이터 URL·태그 배열·게임 기록 배열이 저장된다. 게임 기록은 id, 날짜, 0~300 정수 점수, 선택 메모로 구성된다. `strike_user.isAdmin`은 클라이언트 관리자 목업 상태다. 서버 권한이나 보안 경계가 아니다.

프로필의 `isPrivate`는 선택적 비공개 설정이며 기본값은 공개다. 게임 기록의 선택적 `frames`는 1프레임부터의 확정된 누적 점수 배열이다. 입력된 프레임의 페이스는 마지막 누적 점수 ÷ 프레임 수 × 10의 단순 예상치다.
