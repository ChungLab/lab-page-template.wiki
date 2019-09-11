# Jekyll

[Jekyll](https://jekyllrb.com/)은 비슷한 html을 반복해서 생성하는 일을 대신 해 주는 작은 프로그램으로 [Ruby](https://www.ruby-lang.org/) 를 기반으로 하고 웹서버를 내장한다. 

## 설치

운영체제별 설치 방법 ([Windows](https://jekyllrb.com/docs/installation/windows/)/[macOS](https://jekyllrb.com/docs/installation/macos/))
### Windows
1. [Ruby](https://www.ruby-lang.org/) 설치: [이 페이지 상단의 Ruby+Devkit 중 가장 최신 버전](https://rubyinstaller.org/downloads/)을 다운받아 실행해서 설치한다.
   * 사용 중인 OS가 32 bit 버전이라면 x86 으로 끝나는 파일을 다운로드 받고, 아니라면 x64 로 끝나는 파일을 받는다.
   * 잘 모르면 x64 받자. 대부분의 OS가 64 bit 이다.
   * 설치 중 "Use UTF-8 as default external encoding" 에 체크한다.
1. Ruby 설치 확인:
   * Command 창을 연다 (Windows 메뉴에서 cmd 입력 후 엔터)
   * 다음을 입력했을 때 "not installed" "couldn't find" 이런 것 없이 버전이 나오면 설치가 잘 상태.

     `ruby -v`

     `gem -v`
1. Jekyll 설치

   `gem install jekyll jekyll-seo-tag jekyll-paginate`

   `jekyll -v`

## 실행
1. 홈페이지 소스가 있는 폴더로 이동
   * Command 창을 연다 (Windows 메뉴에서 cmd 입력 후 엔터)
   * 홈페이지 소스가 있는 폴더의 주소를 복사 (CTRL-C) 한 후, Command 창에 다음과 같이 입력한다.

   `cd CTRL-V`

1. jekyll (+웹서버) 실행
   `jekyll serve`

1. 홈페이지 확인: 웹브라우저를 열고 주소창에 127.0.0.1:4000 를 입력한다.

1. 이후 홈페이지 소스 코드를 변경하면 즉시 반영된다. 웹브라우저를 새로고침(F5) 하여 확인한다.