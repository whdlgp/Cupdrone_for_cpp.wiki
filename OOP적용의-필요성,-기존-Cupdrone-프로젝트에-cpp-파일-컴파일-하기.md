# OOP화의 필요성

이전의 Cupdrone_flip 을 진행하면서 Cupdrone 소스(MultiWii BaseFlight)에 대해 불편한 점이 있었고, 그러한 불편함의 해결첵으로 OOP(객체지향)를 적용하는 것이 좋다고 생각하여 진행하게 되었다.   

기존 c 프로젝트 기반의 컵드론 소스에 몇가지 불편한 점을 꼽자면,

## 정리의 필요성이 있어보이는 소스

컵드론에 쓰이는 MultiWii BaseFlight의 소스를 한번이라도 보았다면 느낄수 있을것이다.(...)  
기존에 보던 소스가 너무 잡탕소스라서 이 정도는 깔끔한 편이다 느끼시는 분도 있겠지만, 필자의 경우 처음부터 너무 마음에 안들었다.  
(친구집 갔더니 방이 너무 더러워서 대신 치워주고 싶을 정도?)

## 유지/보수/설계의 어려움

프로젝트가 길고 유용하게 이용되려면 역시 유지/보수가 간편하고 타 개발자 입장에서 비교적 쉽게 기능을 추가하거나 손을 볼 수 있어야 한다.  
그런대 기존의 컵드론 소스로는 유지/보수가 단연 불편하다. 규모가 조금 커지면 복잡해지기 쉬운 c프로젝트라고 생각할수도 있겠지만,,, 솔직히 이건 좀 아니다 싶다라고 생각했다. 국내 SkyRover 프로젝트를 진행한 분들중 대부분은 하차한 것 같아 보이고, 해봐야 셋팅을 조금 건들이는 정도로 보인다. 때문에 자연스럽게 진입장벽이 높아졌다. 가뜩이나 어지러운 소스에 눈쌀이 찌푸려지는데 문서화도 그다지 잘 되어있다고 보기 어려웠고, 아마 손대려다 화나서 관둔 분들도 좀 있을거다. 

이러한 이유때문에 소스를 비교적 보기 편하게 정리하고, 유지/보수와 새로운 기능을 추가하거나 손보기 용이하도록 문서화 하는 작업이 필요해 보였다.

## 기존 프로젝트를 완전히 뒤바꿀 것인가?

기존의 소스를 완전히 뒤집기 보다는, 기존의 소스를 어느정도 활용하면서 OOP화를 하기로 하였다.  
기존 C 프로젝트 기반의 컵드론 프로젝트는 각 모듈별로 때어내기가 어렵고, 어디서부터 어디까지가 하드웨어에 의존적이고 독립적인지 명확하지가 않았다.   
![](http://i.imgur.com/7ToOI35.png)

따라서 기존의 컵드론 C 프로젝트중 하드웨어에 독립적인 부분을 가려내어 OOP화를 진행하고, 하드웨어에 의존적인 부분(예로 모터용 신호를 생성하기 위한 구체적인 작업 등등)은 API와 같이 이용하여 C 소스를 그대로 이용한다.
![](http://i.imgur.com/7A3WG7E.png)

## C++ 적용을 위한 Makefile 수정, 소스 일부 수정작업
### cpp파일을 이용하기 위한 기존 소스의 수정 작업
가장먼저 main.c 파일을 cpp파일로 변경하는 테스트를 진행하였다. 

일단 기존의 main.c 파일을 main.cpp 파일로 확장자를 변경하였다.

그 후 main파일에 include 되는 해더 파일들을 따로 모아 ctocpp.h 라는 해더파일에 기술하였다.  

기존 main.c 파일  
```cpp
#include "board.h"
#include "mw.h"
#include "thread_main.h"







core_t core;

extern rcReadRawDataPtr rcReadRawFunc;

// receiver read function
extern uint16_t pwmReadRawRC(uint8_t chan);

```

수정 후 main.cpp 파일  
```cpp
#include "ctocpp.h"

core_t core;

extern rcReadRawDataPtr rcReadRawFunc;

```  
ctocpp.h 해더파일 내부
```cpp
/*
 * ctocpp.h
 *
 *  Created on: 2016. 6. 3.
 *      Author: whdlg
 */

#ifndef SRC_CTOCPP_H_
#define SRC_CTOCPP_H_


#ifdef __cplusplus
extern "C" {
#endif

#include "board.h"
#include "mw.h"
#include "thread_main.h"

#ifdef __cplusplus
};
#endif


#endif /* SRC_CTOCPP_H_ */
```

extern "C" 를 이용하여 기존의 C 기반 파일들을 include 하는데 필요한 링크 설정 문제를 해결하였다. 

기존의 main.c 파일 내부 상단에 
```cpp
// receiver read function
extern uint16_t pwmReadRawRC(uint8_t chan);
```
다음과 같은 부분이 cpp 파일과 링크되며 링크에러가 발생하였는데, C 특성상 별도로 extern 처리하지 않아도 전역으로 선언된 부분에 대해 extern 키워드를 이용한 것과 같이 이용가능한 점이 C++과 충돌이 일어난 듯 보였다.
때문에 mw.h 내부를 다음과 같이 수정하였다.

기존 mw.h  
```cpp
// IMU
void imuInit(void);
void annexCode(void);
void computeIMU(void);
void blinkLED(uint8_t num, uint8_t wait, uint8_t repeat);
```

수정 후 mw.h  
```cpp
// IMU
void imuInit(void);
void annexCode(void);
uint16_t pwmReadRawRC(uint8_t chan);
void computeIMU(void);
void blinkLED(uint8_t num, uint8_t wait, uint8_t repeat);
```
위와 같이 변경한 후에 main.cpp 로 바뀐 main파일에서 extern uint16_t pwmReadRawRC(uint8_t chan); 구문을 지워버렸다.

### Makefile 수정

거의 제일 상단에 있는 COMMON_SRC 를 보면 c 파일들을 나열한 것을 볼 수 있을 것이다.
먼저 이 부분의 main.c 를 main.cpp 로 바꾸어 주었다.  
변경전  
```makefile
COMMON_SRC	 = startup_stm32f10x_md_gcc.s \
		   buzzer.c \
		   cli.c \
		   config.c \
		   gps.c \
		   imu.c \
		   main.c \
```
변경후  
```makefile
COMMON_SRC	 = startup_stm32f10x_md_gcc.s \
		   buzzer.c \
		   cli.c \
		   config.c \
		   gps.c \
		   imu.c \
		   main.cpp \
```

이후 toolchain name 부분에 다음과 같이 g++ 컴파일러를 추가시켜 주었다.  
```makefile
# Tool names
CC		 = arm-none-eabi-gcc
CXX		 = arm-none-eabi-g++
OBJCOPY	 = arm-none-eabi-objcopy
SIZE     = arm-none-eabi-size
```

C 프로젝트에 이용되던 Makefile이기 때문에 cpp파일 관련 규칙이 정의되지 않았다. 하단의 Compile 관련 부분에 다음과 같이 c파일과 함께 cpp 파일을 object파일로 만들기 위한 규칙을 추가해주었다. cpp 파일은 g++컴파일러로 컴파일 하며, 옵션은 기존에 gcc에 사용되던 옵션을 그대로 이용한다.  
```makefile
# Compile
$(OBJECT_DIR)/$(TARGET)/%.o: %.c
#	@mkdir -p $(dir $@)
	@echo %% $(notdir $<)
	@$(CC) -c -o $@ $(CFLAGS) $<
$(OBJECT_DIR)/$(TARGET)/%.o: %.cpp
#	@mkdir -p $(dir $@)
	@echo %% $(notdir $<)
	@$(CXX) -c -o $@ $(CFLAGS) $<
```

c, cpp파일에서 만들어진 object 파일(*.o)을 링크해주기 위한 구문을 수정해주었다.  
링크시 g++컴파일러를 이용하여 링크하고, gnu툴체인 내장 라이브러리에서 링크 에러가 발생하여 --specs=nosys.specs $(OTHER_LINK_OPTIONS)을 추가해주었다.  
(스텍오버플로우 뒤적뒤적 하다가 찾았다. http://stackoverflow.com/questions/19419782/exit-c-text0x18-undefined-reference-to-exit-when-using-arm-none-eabi-gcc)

기존
```makefile
$(TARGET_ELF):  $(TARGET_OBJS)
	$(CC) -o $@ $^ $(LDFLAGS)
```

수정 후
```makefile
$(TARGET_ELF):  $(TARGET_OBJS)
	$(CXX) -o $@ $^ $(LDFLAGS) --specs=nosys.specs $(OTHER_LINK_OPTIONS)
```

이후 main.cpp파일을 포함하여도 문제없이 컴파일 되는것을 확인하였고, 향후 cpp파일을 추가할 시 COMMON_SRC에 추가로 작성하는 등의 방법을 이용하면 될 것이다. 