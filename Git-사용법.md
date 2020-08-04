## command

- 원격 저장소 확인<br>
`git remote -v`

- 원격 저장소 변경<br>
`git remote set-url {원격 저장소 이름} {원격 저장소 주소}`<br>
`git remote set-url origin https://github.com/user/repo.git`

- 커밋 취소<br>
`git reset HEAD^`

- 브랜치 생성<br>
`git branch {branch name}`

- 생성된 브랜치 리스트 확인<br>
`git branch`

- 브랜치 이동<br>
`git checkout {branch name}`

- 브랜치 생성 및 이동 한번에 하기<br>
`git checkout -b {branch name}`

- 브랜치 삭제<br>
`git branch -d {branch name}`

- 저장소 브랜치 삭제<br>
`git push origin --delete {branch name}`

- 브랜치 병합<br>
`git merge {병합할 branch name}`


## branch

- 기존 파일과 상관없이 따로 독립적인 공간을 만들어 파일을 수정할 수 있게 해주는 것이 브랜치 입니다.
- 브랜치는 여러개를 만들 수 있고 브랜치 사이를 자유롭게 이동할 수 있습니다.
- Git에서는 브랜치를 만들어 작업을 진행하고 나중에 Merge하는 방식을 권장한다고 합니다.
- Git은 HEAD 라는 포인터가 있는데 HEAD는 지금 작업하는 로컬 브랜치를 가리킵니다.
- 브랜치를 새롭게 생성하더라도 HEAD는 자동으로 변경되지 않기 때문에
- checkout 명령어를 통해 브랜치를 이동한 후 작업을 진행해야 합니다.

### 브랜치 네이밍

|name|feat|
|---|---|
feature|기능 추가 또는 확장 중
hotfix|릴리즈 된 소스에서 긴급 수정
junk|테스트

- 지점 이름 앞에 "그룹화" 토큰을 사용하십시오.

```
group1/foo
group2/foo
group2/bar
group3/bar
group1/sub1/bar
group1/sub2/baz

feature/gnb/typeC
```

### 병합(merge)

* [브랜치와 Merge의 기초](https://git-scm.com/book/ko/v2/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EB%B8%8C%EB%9E%9C%EC%B9%98%EC%99%80-Merge-%EC%9D%98-%EA%B8%B0%EC%B4%88)


## 읽을거리

* [Git 커밋 메시지 작성법](https://item4.blog/2016-10-31/How-to-Write-a-Git-Commit-Message/)
* [Git Flow와 자주 사용되는 Git 명령어들](https://www.holaxprogramming.com/2018/11/01/git-commands/)
* [우린 Git-flow를 사용하고 있어요](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)