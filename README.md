# 한영교회 문방구 포인트 홈페이지

GitHub Pages에서 그대로 열리는 정적 웹페이지입니다. 포인트 저장은 무료 서비스인 Firebase를 씁니다.

## 폴더 구성

- `index.html`: 홈페이지 (소개, 예배 안내, 문방구 포인트, 공지, 일정, 사진과 영상)
- `points/index.html`: 포인트 확인과 적립 페이지
- `points/firebase-config.js`: Firebase 설정값을 넣는 파일
- `points/firestore.rules`: 선생님만 포인트를 쓸 수 있게 하는 보안 규칙

## 한 번만 하는 설정 (Firebase, 무료)

1. console.firebase.google.com 에서 구글 계정으로 들어가 "프로젝트 추가"를 눌러 새 프로젝트를 만듭니다. (Google 애널리틱스는 꺼도 됩니다.)
2. 왼쪽 메뉴 "빌드, Firestore Database"에서 데이터베이스를 만듭니다. 위치는 `asia-northeast3`(서울)을 고르고, 모드는 "프로덕션 모드"를 고릅니다.
3. "빌드, Authentication"에서 시작하기를 누르고, 로그인 방법에서 "Google"을 켭니다.
4. 프로젝트 설정(톱니바퀴)에서 웹 앱(`</>`)을 추가합니다. 나오는 `firebaseConfig` 값을 `points/firebase-config.js`의 같은 칸에 붙여 넣습니다.
5. Firestore의 "규칙" 탭에 `points/firestore.rules` 내용을 붙여 넣고, 목록 안의 `'선생님1@gmail.com'` 자리에 선생님들의 구글 이메일을 적은 뒤 "게시"를 누릅니다.
6. Authentication의 설정에서 "승인된 도메인"에 `내아이디.github.io`를 추가합니다.

## GitHub Pages로 공개하기

1. 이 폴더의 파일을 모두 저장소 최상위에 올립니다. (`index.html`, `README.md`, `points` 폴더 전체)
2. 저장소의 Settings, Pages에서 Source를 "Deploy from a branch", 브랜치 `main`, 폴더 `/ (root)`로 정하고 저장합니다.
3. 잠시 뒤 `https://내아이디.github.io/저장소이름/`에서 열립니다. 포인트 페이지는 `.../points/`입니다.

## 쓰는 방법

- 부모님과 아이: 포인트 페이지에서 이름을 정확히 입력하고 "찾기"를 누릅니다.
- 선생님: "선생님 로그인"으로 구글 로그인을 하면 친구 추가, 포인트 기록, 기록 취소, 친구 지우기가 보입니다. 규칙에 적은 이메일만 쓸 수 있습니다.

## 알아 둘 점

- 이름을 정확히 아는 사람만 그 친구의 포인트를 볼 수 있고, 전체 목록은 선생님만 봅니다. 그래도 인터넷에 공개된 주소이니 이름은 이름만 쓰고 연락처 같은 정보는 넣지 마세요.
- 날짜가 일요일인지는 화면에서만 막습니다. 선생님 계정으로 직접 데이터를 고치면 막지 못합니다.
- 비어 있는 `[ ]` 글자는 `index.html`에서 찾아 실제 내용으로 바꿉니다. 색과 글꼴은 파일 맨 위에서 바꿀 수 있습니다.
