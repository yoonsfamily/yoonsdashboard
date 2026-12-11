# 우리 가족 대시보드

가족끼리 함께 쓰는 대시보드입니다. 달력, 할 일, 스티커 레벨, 등원 미션, 정리 타이머, 여행 준비물이 있고, Firebase(Firestore)로 가족 기기끼리 실시간 동기화됩니다.

- 가족 정보(이름, 생일, 할 일 목록 등)는 코드에 없고 Firestore에만 저장됩니다. 앱의 **설정** 탭에서 고칩니다.
- 데이터는 `firestore.rules`에 적은 가족 구글 계정으로 로그인해야만 읽고 쓸 수 있습니다.
- 날씨는 Open-Meteo에서 가져옵니다 (키 필요 없음).

## 설정
1. `firebase-config.js`에 Firebase 웹 앱 설정값 넣기
2. Firebase Authentication에서 Google 로그인 사용, 승인된 도메인에 `yoonsfamily.github.io` 추가
3. Firestore 규칙에 `firestore.rules` 내용을 붙여 넣고 가족 이메일로 바꾸기
