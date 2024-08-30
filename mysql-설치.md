. 사이트 방문 (2023.06.05 기준 8.0.33.0 설치 확인 함)
https://dev.mysql.com/downloads/windows/installer/8.0.html

. 로그인 ( 아래 nothanks 누르면 되지만 그래도 오라클 가입해두는게 좋음. 최신버전 다운로드 등은 안되는 경우가 있음 )

. 파일 다운(400메가짜리로. 2메가짜리는 진행도중에 실패하는 경우가 있었음. 2메가짜리는 버전 항목이 여러개 나옴. 8.0.x x에 해당하는 버전을 특정 버전으로 설치했다고 해서 아직까지 수업에 문제되는 부분은 없었음)

. 실행

. 커스텀 선택

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_001.png)


![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_002.png)

. << 눌러서 오른쪽 리스트 일단 다 지우고
. mysql server - 에서 mysql server .. 가서 버전까지고 고르고 추가 ( 고르고 오른쪽 녹색 화살표 눌러서 오른쪽으로 이동 )
. application - mysql workbench .. 가서 버전까지고 고르고 - 추가 ( 고르고 오른쪽 녹색 화살표 눌러서 오른쪽으로 이동 )

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_003.png)

. 설치 쭉 진행 .. excute.. (중간에 microsoft visual c++ 설치나오면 동의함 체크 후 설치. 닫기).. next excute next 쭉쭉.. finish next

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_004.png)

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_005.png)

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_006.png)

. 암호 및 암호반복 입력 : 꼭 root ,확인용 root 로 입력하세요 ( 다른거 하면 나중에 까먹어서 헤메고 제가 짠 프로그램 소스에서 직접 다 수정해야 함 )


![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_007.png)

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_008.png)

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_009.png)

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_010.png)

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_011.png)


![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_012.png)

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_013.png)

## mysql workbench 는 위 설치 프로그램에서 선택하면 같이 설치됨

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_014.png)

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_015.png)

![](https://github.com/kittycaravan/lecture/blob/main/%EC%BA%A1%EC%B3%90_%EC%9D%B4%EB%AF%B8%EC%A7%80%EB%93%A4/mysql_workbench%EC%84%A4%EC%B9%98%EC%BA%A1%EC%B3%90/i_016.png)






---
## 세이프모드 해제
. 세이프모드 해제 ( 안하면 delete , update 등이 안됨 )
: 메뉴-edit-pref...-sql editor-스크롤 좀 내려보기-other-safe update 체크해제하기. 워크벤치 껐다 켜. 끝.

---

## 참고 : 설치 후 워크벤치 실행 시 계속 좌하단에 빨간글씨로 db 접속이 안됐다는 메세지가 뜰 경우 >> mysql 관련 프로그램 모두 추가 제거 후 리부팅 후 재설치.
이때 설치경로를 다른 경로로 잡고 하세요(기존 경로의 남은 파일로 인한 영향이 있을 수 있으므로)