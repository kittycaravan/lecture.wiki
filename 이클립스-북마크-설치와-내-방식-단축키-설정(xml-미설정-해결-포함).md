[북마크 플러그인(코드 즐겨찾기) 설치하기] 
설명 : 
https://badayak.com/3585 

플러그인 다운: 
https://marketplace.eclipse.org/content/quick-bookmarks-plugin

이클립스 내 검색:메뉴-help-eclipse marketplace-search ( bookmark ) 로 검색 후 Quick Bookmarks 1.3.1 설치

sts3 는 설치 안됨..
(자체 bookmarks 써야함. 적당히 쓸만하긴 함. 
ctrl-b : 북마크 설정
ctrl+shift+b : show in 북마크
ctrl+alt+b : show view 북마크
..로 설정해서 씀)

설치 후 단축키: 
ctrl-b : 북마크 생성,제거 
ctrl-p : 이전 북마크 
ctrl-n : 다음 북마크 
alt - 숫자 : 번호 북마크 생성 
alt - shift - 숫자 : 번호 북마크 이동
(기본 단축키가 이것들인데 내 맘에 안들어서 아래 참고해서 바꿈)


[내 방식(안드로이드 스튜디오 식) 북마크용 단축키]
window-preferences-general-keys-상단 검색창에 "book" 으로 검색한 결과에서 각각 수정

1.북마크 지정 2번 에서 9번을 alt + 번호 에서 ctrl + shift + 번호로.

2.북마크 이동 2번 에서 9번을 alt + shift + 번호 에서 ctrl + 번호로.





[퀵 북마크 플러그인에서 XML 에 북마크 안되는 문제 – TEXT EDITOR로 연결하여 해결]
https://hygjob.wordpress.com/2012/09/13/%EC%9D%B4%ED%81%B4%EB%A6%BD%EC%8A%A4-%ED%80%B5-%EB%B6%81%EB%A7%88%ED%81%AC-%ED%94%8C%EB%9F%AC%EA%B7%B8%EC%9D%B8%EC%97%90%EC%84%9C-xml-%EC%97%90-%EB%B6%81%EB%A7%88%ED%81%AC-%EC%95%88%EB%90%98/

메뉴-window-preferences 에서 General-Editors-File Association 선택 후 
File Types에서 *.xml을 선택하신 후 
아래쪽에 Associated Editor 에서 Text Editor 선택 후 오른쪽 Default 버튼 클릭.
만약 File Types에 *.xml 없을 경우 Add로 추가 후 진행하면 된다.


## 추천 단축키 커스텀
* 단축키 커스텀 메뉴 - 메뉴-윈도-pre..-검색 keys 로
* keys 메뉴에서 상단 type filter text 입력창에 명령 검색하면 됨.

0. 이 키 설정 화면도 자주 왔다갔다 해야되니까 단축키 지정해두겠음
- key 로 검색
- preferences (general > keys) 고르고 우리 vsc 때의 단축키 지정 창 띄우는 단축키인 ctrl + k 하고 s 로 하겠음 (누를 때는 엔터도 한번 눌러줘야함. 불편)

1. package 익스플로러 창으로 커서 바로가게 하는 단축키 지정 ( ctrl + ` ) 추천
- 검색에 package 로 검색
- 나온 것들 중 show in (package explorer) 선택
- binding 클릭하고 단축키 ctrl + ` 눌러주고 apply 하면 됨.

2. 에디터 창 ( 우리가 코딩하는 창 ) 으로 커서 바로가게 하는 키
- 검색에 f12 (단축키 지정된걸 검색하는 것도 됨) 나 activate editor 로 검색
- ctrl + 1 로 바꾸기 ( 기존 f12 를 백스페이스 눌러서 지우고 해야 됨. 안그러면 조합형 단축키가 됨)

3. 북마크(sts3 기준 기본 내장 북마크의 단축키 바꾸기)
- book 으로 검색
- add bookmark 를 ctrl + 2 로 (vsc에서 이걸 추천했었으니 그대로 가겠다는거)
- 이게 끝이 아님. 연속키로 조합되는 기존 단축키들을 다 지워야함. 안그러면 여러 단축키 목록에서 선택해줘야해서. 귀찮..
- 검색에 ctrl+2 (띄어쓰지말고) 하고 나오는 다른애들 다 단축키 지우기


4. 북마크 간 전환 키 설정..은 sts3 는 못함. 그래서 그냥 book마크 메뉴를 ctrl + b 로 지정하겠음
- book 으로 검색
- show view (bookmarks) 를 ctrl + b 로









