# 상태와 저장

`page`, `filter`, `query`, `rankQuery`, `rankPeriod`, `rankWeek`, `rankSemester`, `calculatorRolls`, `currentPost`는 메모리 상태다. `strike_user`는 표시 이름과 이메일을, `strike_posts`는 게시글 배열을 localStorage에 JSON으로 저장한다. 저장 값이 없거나 파싱에 실패하면 기본값을 사용한다. 게시글은 id, category, title, author, date, views, content를 가진다. 초기 랭킹과 게시글은 예시다. localStorage는 사용자 인증이나 보안 저장소가 아니다.

`strike_attending`은 참여 신청한 예시 모임의 ID 배열이다. 이 브라우저에서 공유되며 사용자 계정별로 구분되거나 서버에 전송되지 않는다.

`strike_members`는 브라우저에서 가입한 이메일과 표시 이름의 대응표다. `strike_profiles`는 `member:이메일` 또는 `sample:이름`을 키로 하는 프로필 객체이며 이름, 사진 데이터 URL, 관리자 태그와 `{id, date, score, note, frames?}` 게임 기록 배열과 `isPrivate` 공개 범위을 담는다. 프로필 사진은 1MB 이하 이미지다. `strike_user.isAdmin`은 관리자 목업 여부다. 이 데이터는 동일 브라우저에서만 사용되며 실제 인증·인가 또는 계정 간 공유가 아니다. 예시 랭킹과 사용자 기록은 별개다. 비공개 프로필은 랭킹에서 제외하고 본인 외에는 상세 기록과 MBTI를 표시하지 않는다. 이전 기록의 `frames`와 `isPrivate`가 없으면 각각 미입력과 공개로 처리한다.

계산기로 저장한 게임은 선택적 `frameRolls`에 프레임별 투구 핀 수를 보관한다. 이전 기록과 직접 입력 기록에는 이 필드가 없을 수 있다.
