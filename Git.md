본 문서는 Git의 사용 규칙에 대해 서술한다.

# commit의 범위
- 하나의 기능이 완료되면 commit을 한다. 두가지 상반되는 기능, 예를 들어 하드웨어 A 수정, GUI chart view 추가 두가지 작업을 동시에 commit하지 않는다.
- error fix의 경우 예외적으로 동시에 commit이 가능하나, 권장하지 않는다.

# commit message 형식
- commit message 첫 행은 수정 또는 추가된 기능을 간략하게 서술한다.
- 각 파일 별로 수정된 내용을 추가한다.
>Analog out 제어 기능 추가
>
>analog_ctrl.cs
>- 수정 1
>- 수정 2

# 버전 관리할 file 목록
- 불필요한 파일은 업로드하지 않는다. .gitignore를 활용할 것
- commit 전 diff로 수정 내역 점검한다.