# **브랜칭 전략**

** Git-flow를 베이스로 하되, 약간 변형해서 사용했습니다.  
<br />
<br />
<br />

<img alt="이미지 없음" src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fd0jlEM%2FbtqHT0ytaml%2F3dJEdK8KNUQxPZzjzKjZo1%2Fimg.jpg" width="60%">

## 사용 브랜치 정리

※참조 :

Git-flow를 사용했을 때 작업을 어떻게 하는지 살펴보기 전에 먼저 Git-flow에 대해서 간단히 살펴보겠습니다.Git-flow에는 5가지 종류의 브랜치가 존재합니다. 항상 유지되는 메인 브랜치들(master, develop)과 일정 기간 동안만 유지되는 보조 브랜치들(feature, release, hotfix)이 있습니다.

- master : 제품으로 출시될 수 있는 브랜치
- develop : 다음 출시 버전을 개발하는 브랜치
- feature : 기능을 개발하는 브랜치
- release : 이번 출시 버전을 준비하는 브랜치
- hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치

### main repository
|브랜치이름|설명|
|:------:|:---:|
|main|테스트3|
|gh-pages|테스트3|
|develop|테스트3|
|design|테스트|

### fork한 repository
|브랜치이름|설명|
|:------:|:---:|
|master|테스트3|
|feature-name|테스트3|

---
## 구조

- 구조 : feature(origin) > develop(upstream) > master(upstream) > gh-pages(upstream)
- develop과 master가 base가 된다.
- upstream 레포지토리에서는 기능 구현이 완료된 사항만 반영한다.
- 그 외 기능 구현 작업은 origin 레포지토리에서 구현 후 upstream레포지토리에 반영한다.

1. master에서 develop을 분기한다.
2. 이슈가 발생하면 upstream 레포지토리에 이슈를 등록한다.
3. origin 레포지토리의 feature-name 브랜치에서 기능 구현을 한다.
4. 기능 구현이 완료되면 feature를 origin에 push한다.
5. upstream의 develop 브랜치에 pull request를 보낸다.
6. 리뷰를 받고 upstream의 develop 브랜치에 rebase merge를 한다.
7. 배포를 위한 준비가 완료 되면 develop 브랜치를 master브랜치에 merge한다.
8. gh-pages 브랜치에서 배포한다. (?)

