# 상태와 저장

`page`, `filter`, `query`, `rankPeriod`, `currentPost`는 메모리 상태다. `strike_user`는 표시 이름과 이메일을, `strike_posts`는 게시글 배열을 localStorage에 JSON으로 저장한다. 저장 값이 없거나 파싱에 실패하면 기본값을 사용한다. 게시글은 id, category, title, author, date, views, content를 가진다. 초기 랭킹과 게시글은 예시다. localStorage는 사용자 인증이나 보안 저장소가 아니다.

`strike_attending`은 참여 신청한 예시 모임의 ID 배열이다. 이 브라우저에서 공유되며 사용자 계정별로 구분되거나 서버에 전송되지 않는다.
