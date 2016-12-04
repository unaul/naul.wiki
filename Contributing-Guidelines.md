**나얼 페이지 개발 가이드**

1. https://github.com/unaul/naul 에서 작업할 공간으로 fork를 합니다.
2. fork로 생성된 repository에서 작업할 local로 git clone 해옵니다.
3. npm install 로 node module 들을 설치합니다.
4. git remote add [원하는 remote 별명] https://github.com/unaul/naul.git 으로 remote를 추가합니다.

5. 작업하고 싶은 local branch로 이동합니다.
6. npm run dev로 webpack을 켜놓고, localhost:8080에서 확인하면서 작업합니다.
6. 작업을 하다가 commit을 하고 싶으면 npm test 로 error가 나지 않음을 확인하고, (error가 나면 고치고) commit을 합니다.
7. git push origin [작업한 브랜치 이름] 으로 fork해온 자신의 repository로 올립니다.
8. unaul/naul의 적절한 branch로 pull request를 만듭니다.