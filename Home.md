# lab-page-template 을 이용해서 GitHub에 Lab Home Page 만들기!

## GitHub 가입
1. [GitHub.com](https://github.com/) 페이지 좌상단의 Sign-up 을 눌러 회원가입을 한다.
1. 무료 등급 회원도 충분함
![](https://github.com/gehoon/public/blob/master/01_GitHub.jpg)

## Template 복사
1. https://github.com/ChungLab/lab-page-template 에 가서 초록색 "Use this template"를 누른다.
![](https://github.com/gehoon/public/blob/master/02_template_files.jpg)
1. Repository name이 중요하다. GitHubID.github.io 이렇게 입력한다 (만약 GitHub ID가 aaaa 라면 aaaa.github.io)
1. 나머지는 중요하지 않다.
![](https://github.com/gehoon/public/blob/master/03_page_creation.jpg)

## 홈페이지 생성 확인
1. http://GitHubID.github.io 에 접속해본다.
1. 접속이 안 되면http://GitHubID.github.io/index.html 에 접속해본다. 잠시 기다리면 해결되고 http://GitHubID.github.io 로도 접속가능해진다.
1. 그래도 접속이 안 되면 우측 상단의 Setting을 누른 후
![](https://github.com/gehoon/public/blob/master/04_page_setting.jpg)
1. 가장 아래로 스크롤 하여 GitHub Page 생성이 잘 되었는지 확인한다.
![](https://github.com/gehoon/public/blob/master/05_github_page.jpg)
1. 에러메세지에 따라 해결해준다.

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
1. 연구실의 정보는 _data 폴더에 저장한다.
   * info.yml: 간단한 소개, 주소, 연락처 등 일반적인 정보
   * funding.csv: 연구과제 정보
   * members.yml: 연구실 멤버 정보
   * research.yml: 연구실에서 추구하는 연구 소개
   * projects.yml: 진행중인 프로젝트 
   * publications.csv: 연구성과 정리
   * notice.yml: 여기에 있는 내용이 메인 페이지의 공지사항으로 노출된다.
1. csv 파일의 경우 입력할 양이 많으면 excel에서 작업 후 '콤마로 분리된 파일(csv)' 로 저장하여 업로드 해도 된다.
