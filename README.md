# OH!PŬ Lab. Official page

러브인포(luvinfo) `pure` 홈 백업(2026-12-12)을 깃허브 페이지(GitHub Pages)용으로 옮긴 버전입니다.

## 파일 구성

```
index.html              페이지 전체 (대문 + 본문 + 배경음악 + 배너)
assets/icon.png         파비콘·홈 화면 아이콘 (토끼)
assets/my-banner.webp   내 배너 원본 (다른 분이 퍼 갈 때 쓰는 이미지)
assets/banners/         Support 탭 배너 이미지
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
| 배너 | `<div class="bnl">` 안의 `<a>` 한 줄이 배너 하나 |

배너 중 이미지가 없는 칸은 이름 글자로 보입니다. 이미지를 넣으려면 그 줄의 `<b>이름</b>`을 `<img src="이미지 주소" alt="이름">`으로 바꾸면 됩니다.

## 참고

- 배경음악(유튜브)은 깃허브 주소로 열었을 때 재생됩니다. 컴퓨터에서 index.html을 더블클릭해 열면 유튜브가 재생을 막을 수 있습니다.
- 대문에서 ENTER를 누르면 배경음악이 시작됩니다. 왼쪽 아래 음표 버튼으로 재생/일시정지, 옆 버튼으로 다음 곡입니다.
