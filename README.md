# 이만두의 여행기록

3D 지구본 위로 서울에서 다녀온 나라까지 비행기가 날아가는 여행 기록 사이트예요.
`index.html` 파일 하나로 동작하고, 빌드 과정이 필요 없어요.


## GitHub Pages로 배포하기

### 1. 저장소 만들기
1. GitHub에 로그인한 뒤 오른쪽 위 **+ → New repository**를 눌러요.
2. 저장소 이름을 정해요. 예: `imandu-travel`
3. **Public**을 골라요. 무료 계정은 Public 저장소만 Pages를 쓸 수 있어요.
4. **Create repository**를 눌러요.

### 2. 파일 올리기
웹에서 올리는 방법:
1. 새 저장소 화면에서 **uploading an existing file**을 눌러요.
2. 이 폴더의 파일을 모두 끌어다 놓아요: `index.html`, `README.md`, `.nojekyll`, `.github` 폴더
   - `.github`, `.nojekyll`처럼 점으로 시작하는 파일은 컴퓨터에서 숨겨져 있을 수 있어요.
     - Mac: Finder에서 `Cmd + Shift + .`
     - Windows: 탐색기 **보기 → 숨긴 항목** 체크
3. **Commit changes**를 눌러요.

터미널로 올리는 방법:
```bash
cd imandu-travel
git init
git add .
git commit -m "이만두의 여행기록"
git branch -M main
git remote add origin https://github.com/<내-아이디>/imandu-travel.git
git push -u origin main
```

### 3. Pages 켜기
1. 저장소의 **Settings → Pages**로 가요.
2. **Build and deployment → Source**를 **GitHub Actions**로 바꿔요.
3. **Actions** 탭에서 `Deploy to GitHub Pages`가 초록색 체크가 될 때까지 1~2분 기다려요.
4. 주소는 `https://<내-아이디>.github.io/imandu-travel/` 이에요.

이후에는 `index.html`을 고쳐서 올릴 때마다 자동으로 다시 배포돼요.

> Actions가 어렵다면 **Source**를 **Deploy from a branch**로 두고 `main` / `/ (root)`를 골라도 똑같이 동작해요.
> 이때는 `.github` 폴더가 없어도 돼요.

## 알아 두기
- 기록과 사진은 **방문한 사람의 브라우저에만** 저장돼요.
  - 사이트 주소를 다른 사람에게 보내도 내 기록이 보이지 않아요. 그 사람에게는 예시 기록이 보여요.
  - 같은 이유로, Claude에서 쓰던 기록은 GitHub 사이트에 자동으로 넘어가지 않아요.
- 기록을 옮길 때는 **백업 저장 → 백업 불러오기**를 쓰면 돼요. 사진도 함께 옮겨져요.
- 세계 지도 데이터는 jsDelivr CDN에서, 글꼴은 Google Fonts에서 불러와요. 인터넷이 끊기면 대략적인 대륙 모양으로 표시돼요.
