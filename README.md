# 정산방 (settle-room)

링크로 같이 들어와 지출을 입력하고 정산하는 모바일 웹앱. 빌드 없이 파일 3개(index.html, config.js, database.rules.json)로 동작합니다.

## 1. 체험 모드 (설정 없이)
`index.html`을 브라우저로 열면 바로 동작합니다. 데이터는 그 기기에만 저장됩니다.
(file:// 로 열면 일부 브라우저에서 모듈 스크립트가 막힐 수 있어요. 그땐 2번처럼 배포하거나 로컬 서버로 여세요.)

## 2. 실시간 공유 켜기 (Firebase)
1. console.firebase.google.com 에서 프로젝트 생성
2. 빌드 > Realtime Database > 데이터베이스 만들기 (위치는 아시아 권장, 잠금 모드)
3. Realtime Database > 규칙 탭에 `database.rules.json` 내용을 붙여넣고 게시
4. 프로젝트 설정 > 내 앱 > 웹 앱 추가 > 나오는 firebaseConfig를 `config.js`의 `firebase`에 붙여넣기
   - `databaseURL`이 빠져 있으면 Realtime Database 화면 상단 주소를 직접 넣으세요.
5. Vercel에 이 폴더를 배포 (vercel.com > Add New > Project, 또는 폴더 드래그)

## 3. 사용 흐름
1. 총무가 "새 정산방 만들기" → 링크 공유 버튼으로 단톡방에 올리기
2. 멤버가 링크로 접속해 "나는 누구예요?"에서 이름 선택(없으면 새로 입력)
3. 각자 지출 항목 추가, 참석자 체크, 송금 완료 체크

## 보안 메모
- 로그인이 없고, 방 주소(무작위 6자리)를 아는 사람은 누구나 읽고 쓸 수 있습니다. 동호회처럼 믿는 사람끼리 쓰는 용도입니다.
- 규칙상 rooms 전체 목록은 읽을 수 없습니다.
- 금액이나 이름 등 민감한 정보는 넣지 마세요.
