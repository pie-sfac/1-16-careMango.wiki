# Branch Strategy

> github-flow strategy (custom) 를 사용합니다.

### 🌳 Branch List

* main : 출시할 브랜치
  * hotfix : 버그 수정 브랜치 (main까지 다 머지가 된 상태에서 발견된 버그를 수정하는 용도)
* develop : 다음 출시 버전 개발 브랜치
  * feature : 기능 개발 브랜치
  * bug : 이슈가 닫힌 기능에 대해 버그를 수정할 경우 해당 브랜치에서 bug 브랜치 생성하여 작업
  * refactor : 이슈가 닫힌 기능에 대해 리팩터링을 할 경우 해당 브랜치에서 refactor 브랜치를 생성하여 작업

main → develop → feature

### 🌿 Branch Name Format

`develop` → `{branchType}/#{issueNum}`

✅ `feature/#20`, `refactor/#77` <br>
⛔️ `bug/버그해결`, `feature/20`