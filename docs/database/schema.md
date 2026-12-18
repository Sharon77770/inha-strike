# 저장 데이터

실제 데이터베이스는 없다. 브라우저 localStorage의 `strike_user`는 `{name, email}` 또는 null, `strike_posts`는 `{id, category, title, author, date, views, content}` 객체 배열이다. 값은 브라우저와 사이트 출처에 종속되며 사용자가 수정하거나 삭제할 수 있다. 비밀번호는 저장하거나 검증하지 않는다.
