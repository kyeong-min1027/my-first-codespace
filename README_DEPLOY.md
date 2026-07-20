GitHub Pages 배포 안내

옵션 1 — `docs/` 폴더 사용 (간단)
- 이미 `docs/index.html`이 생성되어 있습니다.
- GitHub 리포지토리의 Settings → Pages로 이동하여 "Source"를 `main` branch / `docs/` folder로 설정하세요.
- 저장 후 몇 분 안에 사이트가 활성화됩니다. URL은 `https://<username>.github.io/<repo>/` 형식입니다.

옵션 2 — GitHub Actions로 자동 배포 (자동화)
- `.github/workflows/gh-pages.yml` 워크플로가 추가되어 있습니다.
- 워크플로는 `main` 브랜치에 푸시될 때마다 `docs/` 폴더 내용을 `gh-pages` 브랜치로 배포합니다.
- 일반적으로 추가 설정은 필요 없으며, 푸시 후 Actions 탭에서 실행 상태를 확인할 수 있습니다.

로컬에서 미리 확인하기

- 간단한 HTTP 서버로 확인하려면 (Python 사용):

```bash
python3 -m http.server 8000 --directory docs
```

- 또는 루트에서 다음 명령으로(현재 파일 기준):

```bash
python3 -m http.server 8000
```

그 후 브라우저에서 `http://localhost:8000/docs/` 또는 `http://localhost:8000/` 를 엽니다.

문제가 있으면 알려주세요 — 자동 배포 설정도 도와드리겠습니다.