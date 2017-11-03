# 이걸 기존 소스를 C++로 바꿨다고 봐야하나,,,

일단, 초기 시도는 기존 컵드론 C 소스의 API 부분들을 C++화 하고, 전체적인 구조를 좀더 이쁘게 개선하는 방향으로 진행하려 하였다.  
한번 노트에 전체 구조를 간략하게 리딩하며 정리해보기도하고, 커피 한잔 하면서 곰곰히 생각해본결과, Cupdrone의 소스(STM32f103을 쓰는)는 답이없다는 결론(,,,)을 내리게 되었다. 물론 API부분들을 c++화 해보려고 하기도 하고 그랬는데, 커맨드 값을 받고 처리하는 부분까지는 어떻게 해보겠는데, 그 이상 못하겠더라(더 정확히는 더 스트래스 받기 싫었다. 그것도 못하냐고 실력없는 놈이라고 뭐라한다면,,, 할말이없다).

그래서 그냥 구조 자체를 내가 새로 만들고, 기존 프로젝트에서 지금 당장 쓸 부분만 가져와 사용하는 것으로 노선을 변경했다.

## 일단 기본 코딩스타일

기본은 Allman이다(완벽한 Allman 스타일은 아니다).  
적어도 
```cpp
if(...){
}
```
이 아닌
```cpp
if(...)
{
}
```
만 맞춰주면 고마울듯

탭은 스페이스바(4개)로 처리하지 않는다. Tab only(변경 가능성은 있음)

가능한 한 싱글턴 패턴을 활용하여 클레스를 두번 이상 인스턴스화 하지 않는다.

## 상태머신과 모드를 이용한 설계

![](http://i.imgur.com/hMkzeRZ.png)  
(이 그림은 어디까지나 예시로, 여기 있는 것들 전부 구현한건 아닙니다.)

일단 저 '모드'라는게 뭘 의미해서 저런 단어를 사용한건지 말해야 겠다. 필자는 skyrim 이라는 게임을 하고, 모든 skyrim 덕들이 그러듯이 온갓 모드를 덕지덕지 붙여 다른게임을 만들어놨다 ~~(현제 목표는 엘린으로 하램을 만들어 암살자로서 이름을 떨치는 것이다.)~~.  
이 게임의 특이한 점은 게임사쪽에서 만든 DLC보다 일반 여타 민간 개발자들이 만들어 사용자가 직접 추가하는 '모드'가 있다는 점. 다른 취미 개발자 들이 게임의 버그를 고치거나 여러 기능을 추가하는 모드 ~~(엘린,,,)~~ 를 만들고 사용자는 모드를 관리하고 정리할 수 있는 모드 매니저 프로그램을 이용해 게임에 추가한다.  
필자도 언젠가 이와 같은 시스템을 만들어보고 싶다는 생각은 했었지만, 위 예는 규모가 무지 큰 예 이고, 당장 필자가 만든 쿼드콥터용 기능을 쉽게 추가하고 태스트, 연구할 수 있는 환경을 만드는게 목표다.  

skyrim의 모드 매니저들을 보면 다양한 분류에 따라 모드를 정리해뒀다 ~~(엘린 모드를 설치했으면 엘린용 의상 모드가 따로 있다는것과 같다.)~~.따라서 이런 추가할 기능들을 하나의 모드로 보고, 다음과 같이 모드의 종류를 나누었다. 나누는 기준은 그냥 필자가 그동안 드론을 건들이면서 '이렇게 나누는 것이 편하겠다.'고 생각한 것이 기준이다.  

* 위치 제어 모드
* 자세 제어 모드
* 엑추에이터 모드

### 사용자 명령 파서

사용자 명령 파서는 말 그대로 사용자가 보낸 명령이 어떤 명령인지 확인하고, 어떤 동작을 수행해야 하는지 적절하게 분류하는 루틴이다.

![](http://i.imgur.com/UR3On5p.png)

예를 들어 내가 '자세 명령' 을 보낸 후 '내가 원하는 자세 정보'를 보내면, 사용자 명령 파서 쪽에서는 '자세 명령'에 해당하는 내용을 찾은 후, 어떤 함수를 호출하여 '내가 원하는 자세 정보'를 처리할 지 결정한다.

아래는 commandParser.cpp 파일 내부에 있는 내용중 하나로, 코드를 보면 어떤식으로 명령어를 분류하고 처리하는지 대강 알 수 있을 것이다.

```cpp
void commandParser::evaluate(void)
{
	switch(this->dataBuf.cmd)
	{
	case MSP_t::ARM :
		glov->arm = 1;
		break;
	case MSP_t::DISARM :
		glov->arm = 0;
		break;
	case MSP_t::SELECT_MODE :
		uint16_t pos;
		uint16_t attitude;
		uint16_t actuator;

		pos 		= (this->dataBuf.dataBuf[0] << 8) | this->dataBuf.dataBuf[1];
		attitude 	= (this->dataBuf.dataBuf[2] << 8) | this->dataBuf.dataBuf[3];
		actuator 	= (this->dataBuf.dataBuf[4] << 8) | this->dataBuf.dataBuf[5];

		mode->commandParse(pos, attitude, actuator);

		break;
	case MSP_t::SET_RAW_RC_TINY :
		attitudeMode->receiveCommand(this->dataBuf.dataBuf);
		break;
	}
}
```

여기서는 각 부분이 어떤식으로 동작하는지 까지는 다루지 않을것이다. 다만 위와 같이 만들어 놨다는 것만 기억해도 될 듯하다.

### 모드 컨트롤러

게임 Skyrim 에서라면 모드 매니저는 사용자가 모드를 추가하고, 관리하는 일을 하는 프로그램이다. 다만 본인이 적용할 모드 매니저는 살짝 다른데, 다음과 같은 일을 담당한다.

* 실행할 모드를 결정, 실행
* 함수 포인터로 실행할 모드 추가 관리

말하자면, 기능 추가와 더불어 간단한 스케줄링 기능도 담당한다고 보면 된다. 프로세스와 쓰레드와 같이 분류하자면, 모드 매니저가 프로세스고 그 내부에 다양한 모드들이 쓰래드로 돌아간다고 봐도 될 것 같다.

라고 거창하게 말하지만 그냥 실행할 함수를 선택, 실행하는게 대부분. 이런 애매함 때문에 실제로 파일 이름은 모드 '매니저'가 아닌 '컨트롤러'로 정했다.

modeController.h 해더파일을 잠깐 보도록 하자.

```cpp
/*
 * modeController.h
 *
 *  Created on: 2016. 8. 11.
 *      Author: ChoYG
 */

#ifndef SRC_MODECONTROLLER_MODECONTROLLER_H_
#define SRC_MODECONTROLLER_MODECONTROLLER_H_

#include "cupdroneapi.h"

class modeController
{
public:
	static modeController* getInstance() { return &modeControllerInstance; }

	void testPrint(void);
	void commandParse(uint16_t pos, uint16_t attitude, uint16_t actuator);
	void process(uint32_t period);

	uint8_t posModeAvailable(void);
	uint8_t attitudeModeAvailable(void);
	uint8_t actuatorModeAvailable(void);

private:
	modeController()
	{
		posModeUse = 0;
		attitudeModeUse = 1;
		actuatorModeUse = 1;

		posModeBit = 1;
		attitudeModeBit = 4;
		actuatorModeBit = 4;
	}

	static void (*posMode[])(void);
	static void (*attitudeMode[])(void);
	static void (*actuatorMode[])(void);

	uint8_t posModeUse, attitudeModeUse, actuatorModeUse;
	uint16_t posModeBit, attitudeModeBit, actuatorModeBit;

	void modeSelect(void);

	static modeController modeControllerInstance;
};

#endif /* SRC_MODECONTROLLER_MODECONTROLLER_H_ */
```

__모드가 사용유무 확인용 변수__
```cpp
uint8_t posModeUse, attitudeModeUse, actuatorModeUse;
```
쉽게 이 변수들이 1이면 각 모드들을 사용하는거고, 0이면 아닌거다.

__각 모드의 어떤 기능이 실행될 지 설정할 비트__
```cpp
uint16_t posModeBit, attitudeModeBit, actuatorModeBit;
```
일단 위 Use 변수들이 1로 사용됨으로 설정되어 있어야 모드들이 실행되는데, 어떤 모드들을 실행할지 결정하는 변수다.
비트 단위로 결정하는데, 각각 최대 15개의 모드를 실행할 수 있다.  
굳이 각 모드 별로 15개로 정한 이유는, 모드를 그 이상 덕지덕지 붙일 필요가 있을 까,,, 하는 생각도 있으며, 너무 많으면 모드간 충돌이 일어날 가능성이 있기 때문이다. 

예로 attitudeModeBit 에 0x04 를 넣어보도록 하자. 이는 2진수로 0000_0100 이며, 하위 2번(0번부터 시작)비트가 1이다. 그러면 3번째로 지정된 모드를 실행하게 된다. 

모드의 순서는 함수 포인터로 배열에 작성할 때 순서를 따른다.

modeController.cpp 에 보면 다음과 같은 구문이 있다.

```cpp
void (*modeController::posMode[])(void) = {noUse, posDebug, posPrimary};
void (*modeController::attitudeMode[])(void) = {noUse, attitudeDebug, attitudePrimary};
void (*modeController::actuatorMode[])(void) = {noUse, actuatorDebug, actuatorPrimary};
```

여기서 0번 비트를 설정하면 noUse가, 1번 비트를 설정하면 Debug가, 2번 비트를 설정하면 Primary 모드를 실행한다. 
이때 각 비트는 중복 설정될 수 있다. 예로 이진수로 0b00000111 과 같이 실행해도 되지만, 좀 이상하다. 사용안함과 디버깅과 기본모드를 같이 돌린다? 라는 느낌이 되어버리니,,,  

현제로써는 모드의 충돌과 유효함 여부를 판별할 장치가 마련되어 있지 않다. 모드 컨트롤러는 그냥 위 비트에 세팅된 대로 실행을 한다. 본인으로써는 이 안전장치도 같이 설계를 해보고 싶었지만, 일단 어떻게 설계할가도 문제고, 원래 이게 모드를 지향하는 Skyrim에서도 문제가 되는 부분이다. 현제로써는 사용자가 조심하는 수밖에 없다.

원한다면 위 배열 뒤쪽에 실행할 함수를 하나 더 만들어서 모드를 추가하는것도, 지워서 제거하는것도 가능하다. 다만 기본적으로 다음 비트는 고정된 것으로 본다.

* 0번 : 사용안함(noUse)
* 1번 : 디버깅용(Debug)
* 2번 : 기본모드(Primary)

현제는 자세 제어 모드(attitudeMode)의 기본모드, 엑추에이터 모드(actuatorMode)의 기본모드만 구현이 되어있다. 

더 자세한 내용은 따로 정리하는 것으로,,,