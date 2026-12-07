# happycatbath

인스타 프로필 링크용 미니게임 모음 홈페이지.

## 파일 구조
- `index.html` : 로비(목욕탕 씬). 선풍기 켜기/끄기, 바구니 살펴보기 → 마스크팩 자르기 → 게임 실행
- `img/lobby.jpg` : 배경 렌더 (lobby_egg.blend, Cam_Reels, 1080x1920)
- `img/sign.webp` : 간판만 따로 렌더 (흔들림은 CSS)
- `img/fan.webp` : 선풍기 회전 8프레임 (선풍기 켜기)
- `fonts/Galmuri11.woff2` : 갈무리11
- `games.json` : 게임 목록 (마스크팩 하나 = 게임 하나)
- `games/<게임이름>/index.html` : 각 게임

## 게임 추가하기
1. `games/` 안에 게임 폴더를 넣는다 (예: `games/egg-catch/index.html`)
2. `games.json`에 한 줄 추가:
   `{ "title": "계란 받기", "desc": "설명", "src": "games/egg-catch/index.html", "color": "#f6d48b" }`
   (`face`에 이모지를 넣으면 마스크팩 그림이 바뀜)

## 렌더 이미지를 바꾸면
`index.html` 맨 위 `:root`의 `--fan-x / --fan-y / --fan-size`(선풍기 날개 위치)와
`--bask-x / --bask-y`(살펴보기 버튼 위치)를 화면 기준 %로 맞춘다.

## GitHub Pages로 올리기
1. GitHub에서 새 저장소 만들기 (예: `bathhouse`), Public
2. 이 폴더의 파일을 전부 올리기 (웹에서 "Add file → Upload files"로 드래그해도 됨)
3. 저장소 Settings → Pages → Branch: `main` / `/(root)` → Save
4. 1~2분 뒤 `https://<아이디>.github.io/bathhouse/` 로 접속 → 이 주소를 인스타 프로필 링크에 넣기
