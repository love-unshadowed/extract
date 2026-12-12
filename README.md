# OH!PŬ Lab. Official page

러브인포(luvinfo) `pure` 홈 백업(2026-12-12)을 깃허브 페이지(GitHub Pages)용으로 옮긴 버전입니다.

## 파일 구성

```
index.html              페이지 전체 (대문 + 본문 + 배경음악 + 배너)
assets/icon.png         파비콘·홈 화면 아이콘 (토끼)
assets/my-banner.webp   내 배너 원본 (다른 분이 퍼 갈 때 쓰는 이미지)
banners.json            Support 탭 배너 목록 (관리자 화면에서 등록하면 자동으로 바뀜)
assets/banners/         관리자 화면에서 올린 배너 이미지가 자동으로 생기는 곳
```

## 올리는 법

1. 깃허브에서 새 저장소(Repository)를 만듭니다. 공개(Public)로 만들어야 무료로 페이지가 열립니다.
2. 저장소 화면에서 **Add file → Upload files**를 누르고, 이 폴더 **안의 내용물 전부**(index.html, assets 폴더, README.md)를 끌어다 놓은 뒤 **Commit changes**를 누릅니다.
   폴더째로 올리면 주소 뒤에 폴더 이름이 붙으니, 꼭 안의 내용물만 올려 주세요.
3. **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)**로 고르고 **Save**를 누릅니다.
4. 1~2분 뒤 `https://아이디.github.io/저장소이름/` 주소로 열립니다.
   저장소 이름을 `아이디.github.io`로 만들면 `https://아이디.github.io/` 로 바로 열립니다.

## 고칠 곳 (모두 index.html 안)

| 바꿀 것 | 찾을 글자 |
|---|---|
| 대문 문구·버튼 글자 | `<p id="gate-msg">` / `<button id="gate-enter"` |
| 대문 제목 바·서명 글자 | `#gate-body::before` / `#gate-body::after` 의 `content` |
| 배경음악 곡 목록 | 맨 아래 스크립트의 `const BGM=` (유튜브 주소·제목·아티스트) |

## 배너 등록 (관리자만)

1. **토큰 만들기 (처음 한 번):** 깃허브 오른쪽 위 프로필 → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token
   - Repository access: **Only select repositories** → 이 저장소만 선택
   - Permissions → Repository permissions → **Contents: Read and write**
   - 만든 토큰(`github_pat_…`)을 복사해 둡니다.
2. 사이트 주소 끝에 `#admin`을 붙여서 엽니다. 예: `https://아이디.github.io/저장소이름/#admin`
3. 토큰을 넣고 로그인하면 Support 탭 오른쪽 아래에 **＋ 배너 추가** 버튼이, 배너마다 **×**(삭제) 버튼이 생깁니다.
4. 배너 이미지(파일 또는 이미지 주소), 주소, 배너 이름을 넣고 등록합니다.

- 배너 칸은 5:1 비율입니다. 그림 비율이 다르면 비율을 유지한 채 칸에 맞게 줄이고, 넘치는 쪽 가운데를 기준으로 잘립니다. (파일로 올리면 이 모양대로 잘라서 가로 800px로 저장, GIF는 움직임 유지를 위해 원본 그대로)
- 등록하면 저장소에 바로 저장되고, 방문자 화면에는 깃허브가 다시 배포한 뒤(1~2분) 보입니다.
- 로그인은 그 기기·브라우저에만 남습니다. 등록 창의 **로그아웃**으로 지울 수 있고, 다른 사람 기기에서는 로그인하지 마세요.
- 개인 도메인을 연결해 저장소를 자동으로 못 찾으면 index.html의 `const GH_REPO=''`에 `'아이디/저장소이름'`을 적어 주세요.

## 참고

- 배경음악(유튜브)은 깃허브 주소로 열었을 때 재생됩니다. 컴퓨터에서 index.html을 더블클릭해 열면 유튜브가 재생을 막을 수 있습니다.
- 대문에서 ENTER를 누르면 배경음악이 시작됩니다. 왼쪽 아래 음표 버튼으로 재생/일시정지, 옆 버튼으로 다음 곡입니다.
