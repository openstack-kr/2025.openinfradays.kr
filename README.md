# 2025.openinfradays.kr

OpenInfra Days Korea 2025 행사 사이트의 정적 스냅샷입니다. GitHub Pages로 <https://2025.openinfradays.kr> 에 서비스합니다.

- 원래는 Django 앱이었고, 2026-12-25에 운영 서버의 페이지를 그대로 떠서 정적 파일로 바꿨습니다.
- 로그인·등록 조회·관리자 같은 서버 기능은 없습니다. 행사 기록을 보존하는 용도입니다.

## 고칠 때 주의

- 한글 자모가 분리된(NFD) 파일명이 있고, 페이지가 그 이름 그대로 링크합니다. macOS에서 커밋하려면 먼저 `git config core.precomposeunicode false` 를 넣어야 링크가 깨지지 않습니다.
- `.nojekyll` 이 있어 빌드 없이 파일 그대로 서비스됩니다. `/about` 같은 확장자 없는 주소는 `about.html` 이 응답합니다.
