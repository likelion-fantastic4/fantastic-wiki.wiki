# 🌈 CODE CONVENTION 

### 🍀 Branch strategy 🫡


| prefix  | 설명                                                                      |
| ------- | ------------------------------------------------------------------------- |
| feature | 특정 기능 개발을 위한 브랜치. 개발이 완료되면 develop 브랜치에 merge됨.  |
| develop | 기능 개발이 완료되어 통합되는 브랜치. squash 방식으로 merge됨.            |
| release | QA를 위한 브랜치로 develop에서 분기. 안정화 후 main 브랜치에 merge됨.     |
| main    | 안정적인 상태의 코드가 배포 가능한 운영 환경 브랜치.                    |


### 💎 Commit convention 🛠️
커밋 유형 | 의미
-- | --
Feat | 새로운 기능 추가
Fix | 버그 수정
Docs | 문서 수정
Style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
Refactor | 코드 리팩토링
Test | 테스트 코드, 리팩토링 테스트 코드 추가
Chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
Design | CSS 등 사용자 UI 디자인 변경
Comment | 필요한 주석 추가 및 변경
Rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
Remove | 파일을 삭제하는 작업만 수행한 경우
!BREAKING CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우


