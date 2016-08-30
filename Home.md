#컵드론을 이용한 소형 드론의 소스의 OOP화에 관한 wiki

**컵드론(MultiWii BaseFlight 기반)의 기존 c 소스를 c++을 이용하여 OOP화 하기 위한 작업에 관해 소개하는 글입니다.**  
**네이버 카페 OROCA 에서 오픈소스로 진행하였던 SkyRover Nano(BaseFlight 기반)을 이용하여 진행하였습니다.**  
**하드웨어는 SteamMaker 의 Cupdrone을 이용하였습니다.**

OROCA : http://cafe.naver.com/openrt  
SteamMaker : http://www.steammaker.co.kr

*조영광*
whdlgp@gmail.com

Welcome to the Cupdrone_for_cpp wiki!

-[[OOP적용의 필요성, 기존 Cupdrone 프로젝트에 cpp 파일 컴파일 하기]]  
-[[makefile 수정, 기존 Cupdrone 소스를 API처럼 사용하기]]  
-[[다시 설계한 Cupdrone 소스 구조]]  
-[[src 폴더의 대략적 구조]]  
-[[주변장치를 사용하기 위한 파일들]]  
-[[모드 컨트롤러]]  
-[[정보를 제공하기 위한 파일들]]  
-[[모드 파일]]  
-[[기타 파일]]