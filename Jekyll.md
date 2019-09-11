# Jekyll

## 설치

운영체제별 설치 방법 ([Windows](https://jekyllrb.com/docs/installation/windows/)/[macOS](https://jekyllrb.com/docs/installation/macos/))
### Windows
1. Ruby+Devkit 설치: [이 페이지 상단의 Ruby+Devkit 중 가장 최신 버전](https://rubyinstaller.org/downloads/)을 다운받아 실행해서 설치한다.
   * 사용 중인 OS가 32 bit 버전이라면 x86 으로 끝나는 파일을 다운로드 받고, 아니라면 x64 로 끝나는 파일을 받는다.
   * 잘 모르면 x64 받자. 대부분의 OS가 64 bit 이다.
   * 설치 중 "Use UTF-8 as default external encoding" 에 체크한다.
1. Ruby 설치 확인:
   1. Windows 버튼 클릭 후 cmd 입력
   1. `ruby -v`
   1. 에러 메세지가 없
   1. `gem -v`
1. Jekyll 설치

   `gem install jekyll jekyll-seo-tag jekyll-paginate`

   `jekyll -v`
