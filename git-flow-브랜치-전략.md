# 1. Git Flow 소개


🔔 총 5가지의 branch 구성된다.

`master`  : 기준이 되는 브랜치로 제품을 배포하는 브랜치 입니다.

`develop`  : 개발 브랜치로 개발자들이 이 브랜치를 기준으로 각자 작업한 기능들
을 합(Merge)칩니다.

`feature`  : 단위 기능을 개발하는 브랜치로 기능 개발이 완료되면 develop 브랜치
에 합칩니다.

`release`  : 배포를 위해 master 브랜치로 보내기 전에 먼저 QA(품질검사)를 하기
위한 브랜치 입니다.

`hotfix`  : master 브랜치로 배포를 했는데 버그가 생겼을 떄 긴급 수정하는 브랜
치 입니다.

<img src="https://techblog.woowahan.com/wp-content/uploads/img/2017-10-30/git-flow_overall_graph.png" width="50%" height="50%">

* 1️⃣ 일단 **master** 브랜치에서 시작을 합니다.

* 2️⃣ 동일한 브랜치를 **develop**에도 생성을 합니다. 개발자들은 이 develop 브랜치에서 개
발을 진행합니다.

* 3️⃣ 개발을 진행하다가 회원가입, 장바구니 등의 기능 구현이 필요할 경우 A개발자는
develop 브랜치에서 **feature** 브랜치를 하나 생성해서 회원가입 기능을 구현하고 B개
발자도 develop 브랜치에서 **feature** 브랜치를 하나 생성해서 장바구니 기능을 구현합
니다.

* 4️⃣ 완료된 **feature** 브랜치는 검토를 거쳐 다시 develop 브랜치에 합칩니다.(Merge)

* 5️⃣ 이제 모든 기능이 완료되면 develop 브랜치를 **release** 브랜치로 만듭니다. 그리고
QA(품질검사)를 하면서 보완점을 보완하고 버그를 픽스합니다.

* 6️⃣ 모든 것이 완료되면 이제 release 브랜치를 **master** 브랜치와 **develop** 브랜치로 보냅
니다. **master** 브랜치에서 버전추가를 위해 태그를 하나 생성하고 배포를 합니다.

* 7️⃣ 배포를 했는데 미처 발견하지 못한 버그가 있을 경우 **hotfixes** 브랜치를 만들어 긴급 수
정 후 태그를 생성하고 바로 수정 배포를 합니다.

# 2. Git Flow 진행
![image](https://t1.daumcdn.net/cfile/tistory/99E9D24E5E69CCF224)

1. Organization에서 repository를 개인 원격 저장소로 fork 한다.

2. 개인 로컬저장소로 가져와 remote 설정을 해준다.
 git remote add upstream `Organization 원격 저장소 주소`

3. `develop branch` 에서 작업을 진행하되 기능 작업이 필요한 경우 `feature branch` 를 파서 작업 진행하고 merge 시 commit 기록 보존을 위해 `git merge --no-ff feature` 명령어를 이용하여 `develop branch` 로 merge 진행한다.

4. `feature branch` 에서 작업이 끝나면 해당 브랜치를 삭제한다.

5. 이후 개인 원격 저장소에 push 진행한 후, Organization 원격 저장소에서 Pull
request 진행한다.

6. 작업물 최신화를 위해 push가 끝나면 팀원들은 pull을 받아 작업을 진행하도
록 권장한다.