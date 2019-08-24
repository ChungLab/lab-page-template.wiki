# GitHub Desktop 설치하여 작업하기

파일 한 두개는 GitHub.com 에서 수정이 가능하지만, 많은 파일을 한꺼번에 수정해야 할 때는 local desktop PC 에서 작업하는 게 효과적이다. GitHub 서버에 있는 파일을 local로 다운(clone)받고 수정 후 다시 GitHub 서버로 업로드(commit)하는 작업을 편하게 해주는 프로그램이 GitHub Desktop이다.

## GitHub Desktop 다운받기
1. [https://desktop.github.com/](https://desktop.github.com/)에서 다운받아 설치한다. 
![](https://github.com/gehoon/public/blob/master/09_GitHub_Desktop.jpg)

1. Sign in to GitHub.com 을 클릭하여 로그인한다.
![](https://github.com/gehoon/public/blob/master/10_GitHub_Desktop_Signin.jpg)

1. Configure Git 화면에서 이름과 e-mail 주소를 물어본다. 적당히 입력한다.
   * 의미: Git 의 원래 용도는 문서의 버전관리이다. GitHub Desktop을 이용하여 문서를 수정할 때마다 지금 입력한 이름과 e-mail이 수정한 사람 정보로 입력된다.
![](https://github.com/gehoon/public/blob/master/11_GitHub_Desktop_Configure.jpg)

1. 로그인을 하면 현재 GitHub 에 올라 있는 프로젝트(Repository) 목록이 뜬다. 방금전 만든 GitHubID.github.io 를 클릭하여 다운로드(Clone)한다. 다운로드 위치는 어디든 상관없다.

## 파일 수정
1. 다운받은 파일을 수정할 차례다. Text Editor로 [Atom](https://atom.io/) 을 추천하지만, Windows나 macOS에 기본으로 깔린 text editor로도 충분히 가능하다.
1. 수정해야 할 파일 내용은 [여기를 참고](https://github.com/ChungLab/lab-page-template/wiki/연구실-정보-입력하기)
1. 파일을 수정 후 저장하면 GitHub Desktop 에 수정된 파일 목록이 보인다. 서버로 업로드(Commit)할 파일을 체크한다.
1. 수정한 내용을 간단히 Summary(required) 칸에 요약하고 Commit 버튼을 누른다.
1. 상단의 Push origin 버튼을 눌러 서버로 보낸다.
![](https://github.com/gehoon/public/blob/master/12_GitHub_Desktop_Commit.png)