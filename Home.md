# lab-page-template 을 이용해서 GitHub에 Lab Home Page 만들기!

https://GitHub.com 은 문서의 버전 관리용 Git 서버지만, 간단한 무료 웹호스팅 기능(https://pages.github.com/) 이 있고, 많은 연구실이 이를 이용하여 홈페이지를 운영한다.
* 1분 검색으로 찾은 연구실 홈페이지
  * https://fraser-lab.github.io
  * https://schlosslab.github.io
  * https://iqbal-lab.github.io
  * https://cmustrudel.github.io/
  * https://saramostafavi.github.io

GitHub Pages를 이용하여 운영하는 홈페이지는 GitHubID.github.io 형태의 주소에서 운영되는데, 추후 domain을 구입/취득하여 교체할 수 있다.
  * 예: https://fraser-lab.github.io ---포워딩---> https://fraserlab.com

## GitHub 가입
1. [GitHub.com](https://github.com/) 페이지 좌상단의 Sign-up 을 눌러 회원가입을 한다.
1. 추후 홈페이지 주소는 GitHubIO.github.io 형식으로 되니 ID 선택에 참고할 것
   * 개인 계정을 만든 후 나중에 연구실 계정을 따로 만들어 관리하는 것도 가능
   * 어쨋거나 GitHub계정 ID가 홈페이지 주소로 쓰임
1. 무료 등급 회원도 충분함
![](https://github.com/gehoon/public/blob/master/01_GitHub.jpg)

## Template 복사
1. https://github.com/ChungLab/lab-page-template 에 가서 초록색 "Use this template"를 누른다.
![](https://github.com/gehoon/public/blob/master/02_template_files.png)
1. Repository name이 중요하다. GitHubID.github.io 이렇게 입력한다 (만약 GitHub ID가 aaaa 라면 aaaa.github.io)
1. Public / Private 둘 중에 일단 Public을 선택한다 (추후 변경 가능)
![](https://github.com/gehoon/public/blob/master/03_page_creation.png)
   * 무료 계정으로 홈페이지를 운영하려면 꼭 public repository 이어야 한다.
   * Public repository는 repository 안에 있는 모든 파일이 전체 공개로 설정된다.
   * 무료 계정으로 만든 private repository 로는 홈페이지를 운영할 수 없다.
   * Private repository는 지정된 사용자만 repository 안을 볼 수 있다. 
   * 홈페이지는 어차피 전체 공개를 목적으로 만들기 때문에 public/private 이 큰 의미가 없다. 
   * 그럼에도 불구하고 repository 를 private으로 유지하면서 홈페이지도 서비스 되기를 원하면 [GitHub Education](https://github.com/ChungLab/lab-page-template/wiki/GitHub-Education) (학교 관계자에게 무료로 제공하는 유료 계정)으로 [전환](https://help.github.com/en/articles/applying-for-an-educator-or-researcher-discount)한다. ([방법](https://help.github.com/en/articles/applying-for-an-educator-or-researcher-discount)) 

## 홈페이지 생성 확인
1. http://GitHubID.github.io 에 접속해본다.
1. 접속이 안 되면http://GitHubID.github.io/index.html 에 접속해본다. 잠시 기다리면 해결되고 http://GitHubID.github.io 로도 접속가능해진다.
1. 그래도 접속이 안 되면 우측 상단의 Setting을 누른 후 repository 이름이 "방금만든GitHubID.github.io" 인지 확인 후 아니면 수정한다. 
![](https://github.com/gehoon/public/blob/master/04_page_setting.png)
1. 가장 아래로 스크롤 하여 Danger Zone 바로 윗 부분 GitHub Page 섹션에서 Your site is published at https://GitHubID.github.io/ 라는 메세지가 있는지 확인한다.
![](https://github.com/gehoon/public/blob/master/05_github_page.png)
   * 혹시 GitHub Pages is currently disabled. 라고 하면 Source를 None 에서 master branch 로 변경한다.
   * 그 외 에러메세지에 따라 해결해준다.
1. 혹시 계정이 무료 계정인데 repository가 private으로 설정되어 있다면 Make this repository public을 눌러준다. ([GitHub Education](https://github.com/ChungLab/lab-page-template/wiki/GitHub-Education) 계정이라면 관계 없음.
   * Make this repository public 후 홈페이지 내용을 수정 해야 홈페이지가 전체 공개로 전환된다 (GitHub.com의 오류)
   * 만약 [GitHub Education](https://github.com/ChungLab/lab-page-template/wiki/GitHub-Education) 계정을 사용 중이라면 Make this repository private을 눌러서 private repository로 만들 수 있다.

## 홈페이지 정보 수정
1. template 파일의 내용을 수정해야 하는데, template 파일을 사용하는 PC로 다운받아 수정 후 업로드 하는 방법이 있고, GitHub 서버에서 직접 수정하는 방법이 있다.
   * 다운받아 작업하는 것을 선호하면 [GitHub-Desktop](https://github.com/ChungLab/lab-page-template/wiki/GitHub-Desktop)페이지를 참고한다.
   * GitHub 서버에서 직접 수정한다면 아래 내용을 수행한다.
1. GitHubID.github.io repository의 파일리스트 화면으로 가서 _config.yml 파일을 찾는다.
![](https://github.com/gehoon/public/blob/master/06_file_list.jpg)
1. _config.yml 파일을 수정한다.
![](https://github.com/gehoon/public/blob/master/07_config_editing.jpg)
   * title: 연구실 이름
   * short_labname: 축약 연구실 이름
   * email: 대표 이메일
   * logo: logo 그림 파일 이름. 파일 실체가 img 폴더 안에 들어있어야 한다.
   * description: 검색 엔진을 위한 연구실 소개
   * baseurl: "" 유지할것
   * github_username: 비워둬도 무방
   * google-site-verification: 비워둬도 무방. 홈페이지 접속 통계용
   * paginate: 뉴스를 한 화면에 몇개씩 띄울 것인지 입력

1. 파일을 수정 후 저장(commit)한다. 간략한 주석을 필수로 요구한다. 
![](https://github.com/gehoon/public/blob/master/08_first_commit.jpg)

## 연구실 정보 수정
[여기를 참고](https://github.com/ChungLab/lab-page-template/wiki/연구실-정보-입력하기)