### Welcome to the fcloud-command wiki!

***


#1 **계정 생성** _ㅡ cloud 계정으로 사용할 하나의 mysql 생성_
* mysql 생성 후 id와 pw input값으로 받아 로그인
* socket 이용 ㅡ server에서 생성 시 포트 번호 입력, 해당 포트 번호 client에서 로그인 시 입력해야 함

#2 **명령어 받기**
* socket 이용해 client에서 명령어 받으면 server에서 실행
* 보안상 문제 ㅡ delete 막기 위해 숫자로 선택지 받는 방식으로 명령어 받기

#3 **구현할 기능**
* upload local file to cloud
* download file in cloud to local
* ls - show file list of cloud/local

#4 **서버에 필요한 요소**
* mysql root 계정 존재해야 함
* 실행파일 실행 시 mysql 라이브러리 다운 필요
* 가상머신 실행 시 소켓 연결을 위해 브릿지 필요