# 임도연 포트폴리오

별도의 빌드 과정이나 패키지 설치 없이 GitHub Pages에 배포할 수 있는 정적 사이트입니다.

## GitHub Pages 배포

1. `index.html`, `styles.css`, `script.js`와 이 README를 GitHub 저장소의 최상위(root)에 올립니다.
2. 저장소에서 **Settings → Pages**로 이동합니다.
3. **Build and deployment**의 Source를 **Deploy from a branch**로 설정합니다.
4. 배포할 브랜치(예: `main`)와 폴더 **/(root)**를 선택하고 **Save**를 누릅니다.
5. 배포가 완료되면 Pages 설정 화면에 표시되는 사이트 주소로 접속합니다.

저장소 이름이 `username.github.io`라면 `https://username.github.io/`에서 열리고, 다른 이름이라면 `https://username.github.io/repository-name/`에서 열립니다.

## 내용 수정

- 소개, 프로젝트명·설명·분류, 연락처 및 소셜 링크는 `index.html`에서 수정합니다.
- 색상, 레이아웃, 반응형 스타일은 `styles.css`에서 수정합니다.
- 모바일 메뉴와 프로젝트 필터 동작은 `script.js`에서 관리합니다.
- 이미지 파일을 추가할 때는 저장소 안에 두고 상대 경로(예: `images/project-01.jpg`)로 연결하면 저장소 이름이 URL에 포함되는 Pages 주소에서도 사용할 수 있습니다.
