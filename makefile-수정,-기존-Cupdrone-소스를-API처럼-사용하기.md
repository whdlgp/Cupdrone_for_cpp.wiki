# 메이크파일 수정 및 Cupdrone 소스를 API처럼 이용하기

이전 글에서 makefile을 수정하여 cpp 파일을 컴파일 하는 작업을 진행하였다. 간략하게 말하면 *.cpp용 규칙을 추가로 만들어준 것인데, 이게 기존 baseflight 기반 make 파일에 더럽게 붙인 느낌이 들었다. 일단 가장 짜증났던 점을 몇가지 들어보자.

* src 폴더에 소스 추가시 일일이 소스파일명을 make 파일에 작성해야 된다.
* 어떤건 VPATH로 자동으로 잡게 만들어놨고, 어떤건 사용자가 직접 소스파일명을 작성해줘야 한다.
* Cupdrone용 소스 이외에 다른 타겟을 위한 찌꺼기(?)가 남아있다(원래 baseflight 기반이니,,,).

그래서 다음과 같이 좀 바꿨다.

* 정말(!) 일부 빼고는 VPATH로 소스파일을 찾게끔 변경했다.
* Cupdrone용 타겟 이외에 다른 타겟을 위한 찌꺼기(?)를 제거했다.

## 소스 경로 지정

```makefile
HARDWARESERIAL_DIR = $(ROOT)/src/hardwareSerial
MODECONTROLLER_DIR = $(ROOT)/src/modeController
COMMANDPARSER_DIR = $(ROOT)/src/commandParser
GLOBALCLASS_DIR = $(ROOT)/src/globalClass
POSMODE_DIR = $(ROOT)/src/posMode
ATTITUDEMODE_DIR = $(ROOT)/src/attitudeMode
ACTUATORMODE_DIR = $(ROOT)/src/actuatorMode
ESTIMATION_DIR = $(ROOT)/src/estimation
INERTIALSENSOR_DIR = $(ROOT)/src/inertialSensor
MOTOR_DIR = $(ROOT)/src/motor
```

위와 같이 작성할 소스의 폴더를 미리 만들어놨다. 목적은 위 폴더에 소스를 넣어두면 알아서 VPAHT로 추가 되는 것이다. 

```makefile
SKYROVER_SRC	= startup_stm32f10x_md_gcc.s \
		   $(CUPDRONEAPI_SRC) \
		   $(CUPDRONEAPICPP_SRC) \
		   $(CMSIS_SRC) \
		   $(STDPERIPH_SRC) \
		   $(RTOS_1_SRC) \
		   $(RTOS_2_SRC) \
		   $(RTOS_3_SRC) \
		   $(USB_1_SRC)  \
		   $(USB_2_SRC)	 \
		   $(THREAD_SRC) \
		   $(U8GLIB_SRC) \
		   $(MAIN_SRC) \
		   $(MAINCPP_SRC) \
		   $(HARDWARESERIAL_SRC) \
		   $(HARDWARESERIALCPP_SRC) \
		   $(MODECONTROLLER_SRC) \
		   $(MODECONTROLLERCPP_SRC) \
		   $(COMMANDPARSER_SRC) \
		   $(COMMANDPARSERCPP_SRC) \
		   $(GLOBALCLASS_SRC) \
		   $(GLOBALCLASSCPP_SRC) \
		   $(POSMODE_SRC) \
		   $(POSMODECPP_SRC) \
		   $(ATTITUDEMODE_SRC) \
		   $(ATTITUDEMODECPP_SRC) \
		   $(ACTUATORMODE_SRC) \
		   $(ACTUATORMODECPP_SRC) \
		   $(ESTIMATION_SRC) \
		   $(ESTIMATIONCPP_SRC) \
		   $(INERTIALSENSOR_SRC) \
		   $(INERTIALSENSORCPP_SRC) \
		   $(MOTOR_SRC) \
		   $(MOTORCPP_SRC) \
```

그 후, 원래 소스파일명을 적어야 하였던 곳에 '_SRC' 를 붙인 VPATH로 찾아질 파일명이 자동으로 추가되도록 하기 위한 작업을 하였다.

```makefile
VPATH       := $(VPATH):$(HARDWARESERIAL_DIR)
HARDWARESERIAL_SRC		= $(notdir $(wildcard $(HARDWARESERIAL_DIR)/*.c))
HARDWARESERIALCPP_SRC	= $(notdir $(wildcard $(HARDWARESERIAL_DIR)/*.cpp))

VPATH       := $(VPATH):$(MODECONTROLLER_DIR)
MODECONTROLLER_SRC		= $(notdir $(wildcard $(MODECONTROLLER_DIR)/*.c))
MODECONTROLLER_SRC		= $(notdir $(wildcard $(MODECONTROLLER_DIR)/*.cpp))

VPATH       := $(VPATH):$(COMMANDPARSER_DIR)
COMMANDPARSER_SRC		= $(notdir $(wildcard $(COMMANDPARSER_DIR)/*.c))
COMMANDPARSERCPP_SRC	= $(notdir $(wildcard $(COMMANDPARSER_DIR)/*.cpp))

VPATH       := $(VPATH):$(GLOBALCLASS_DIR)
GLOBALCLASS_SRC			= $(notdir $(wildcard $(GLOBALCLASS_DIR)/*.c))
GLOBALCLASSCPP_SRC		= $(notdir $(wildcard $(GLOBALCLASS_DIR)/*.cpp))

VPATH       := $(VPATH):$(POSMODE_DIR)
POSMODE_SRC				= $(notdir $(wildcard $(POSMODE_DIR)/*.c))
POSMODECPP_SRC			= $(notdir $(wildcard $(POSMODE_DIR)/*.cpp))

VPATH       := $(VPATH):$(ATTITUDEMODE_DIR)
ATTITUDEMODE_SRC		= $(notdir $(wildcard $(ATTITUDEMODE_DIR)/*.c))
ATTITUDEMODECPP_SRC		= $(notdir $(wildcard $(ATTITUDEMODE_DIR)/*.cpp))

VPATH       := $(VPATH):$(ACTUATORMODE_DIR)
ACTUATORMODE_SRC		= $(notdir $(wildcard $(ACTUATORMODE_DIR)/*.c))
ACTUATORMODECPP_SRC		= $(notdir $(wildcard $(ACTUATORMODE_DIR)/*.cpp))

VPATH       := $(VPATH):$(ESTIMATION_DIR)
ESTIMATION_SRC			= $(notdir $(wildcard $(ESTIMATION_DIR)/*.c))
ESTIMATIONCPP_SRC		= $(notdir $(wildcard $(ESTIMATION_DIR)/*.cpp))

VPATH       := $(VPATH):$(INERTIALSENSOR_DIR)
INERTIALSENSOR_SRC		= $(notdir $(wildcard $(INERTIALSENSOR_DIR)/*.c))
INERTIALSENSORCPP_SRC	= $(notdir $(wildcard $(INERTIALSENSOR_DIR)/*.cpp))

VPATH       := $(VPATH):$(MOTOR_DIR)
MOTOR_SRC				= $(notdir $(wildcard $(MOTOR_DIR)/*.c))
MOTORCPP_SRC			= $(notdir $(wildcard $(MOTOR_DIR)/*.cpp))
```

그 후 VPAHT로 각 지정한 경로에서 알아서 소스파일명을 찾게끔 처리해주었다. 이제 저 경로안에 소스를 집어넣으면 알아서 찾아서 컴파일&링크 해줄 것이다.

```makefile
INCLUDE_DIRS	 = $(CUPDRONEAPI_DIR) \
           $(SRC_DIR) \
		   $(STDPERIPH_DIR)/inc \
		   $(CMSIS_DIR)/Include \
		   $(CMSIS_DIR)/Device/ST/STM32F10x \
		   $(RTOS_DIR)/Source/CMSIS_RTOS \
		   $(RTOS_DIR)/Source/include \
		   $(RTOS_DIR)/Source/portable/GCC/ARM_CM3 \
		   $(LIB_DIR)/STM32_USB-FS-Device_Driver/inc \
		   $(LIB_DIR)/USB_Port \
		   $(CUPDRONEAPI_DIR)/thread \
		   $(U8GLIB_DIR)/src \
		   $(HARDWARESERIAL_DIR) \
		   $(MODECONTROLLER_DIR) \
		   $(COMMANDPARSER_DIR) \
		   $(GLOBALCLASS_DIR) \
		   $(POSMODE_DIR) \
		   $(ATTITUDEMODE_DIR) \
		   $(ACTUATORMODE_DIR) \
		   $(ESTIMATION_DIR) \
		   $(INERTIALSENSOR_DIR) \
		   $(MOTOR_DIR) \
```

이후 지정한 경로들을 추가할 경로들 하단에 추가해줬다.

## 그 이외 makefile 변경사항

일단 SKYROVER라는 타겟 이외에는 전부 제거했다. 다른 보드로 포팅하게 된다면 모를까,,, 지금당장 쓸일도 없기 때문이다.

```makefile
CUPDRONEAPI_DIR = $(ROOT)/cupdroneAPI
```

기존 src에 들어있던 원래 Cupdrone 소스파일들은 전부 cupdroneAPI라는 폴더에 옮겼다. Cupdrone의 기존소스를 API처럼 이용하기 위한 작업중 하나인데, 기존 src 폴더를 cupdroneAPI라는 폴더명으로 바꿨다고 생각하면 된다. 그 이후 작업은 위 경로들과 동일하다.

```makefile
LDFLAGS		 = -lm \
		   $(ARCH_FLAGS) \
		   -static \
		   -Wl,-gc-sections,-Map,$(TARGET_MAP) \
		   -T$(LD_SCRIPT) \
		   --specs=nosys.specs $(OTHER_LINK_OPTIONS) \
```

--specs=nosys.specs $(OTHER_LINK_OPTIONS) 는 링커옵션이기 때문에, LDFLAGS 로 옮겼다.

## 기존 Cupdrone 소스를 API처럼 이용하기

새로 작업할 소스를 src폴더에, 기존 Cupdrone 소스를 cupdroneAPI 폴더로 전부 옮겨 위 작업을 해준다.

### cupdroneapi.h

```cpp
/*
 * cupdroneapi.h
 *
 *  Created on: 2016. 8. 11.
 *      Author: ChoYG
 */

#ifndef CUPDRONEAPI_CUPDRONEAPI_H_
#define CUPDRONEAPI_CUPDRONEAPI_H_


#ifdef __cplusplus
extern "C" {
#endif

#include "board.h"
#include "mw.h"
#include "thread_main.h"

#ifdef __cplusplus
};
#endif


#endif /* CUPDRONEAPI_CUPDRONEAPI_H_ */
```

기존 Cupdrone소스들에 기본적으로 추가되었단 board.h, mw.h 파일과 thread_main.h 파일을 추가하는 해더파일이다.  
기존 소스는 c 파일로 작성되어있고, 앞으로 cpp 파일로 작성해야 하기 때문에 __cplusplus 를 활용해서 링크시 문제가 없도록 조치하였다.  
thread_main.h는 지금 당장 쓸일이 없기 때문에,,, 그냥 추가만 해뒀다.

### cupdroneHardwareSetup.h

```cpp
/*
 * cupdroneHardwareSetup.h
 *
 *  Created on: 2016. 8. 11.
 *      Author: ChoYG
 */

#ifndef CUPDRONEAPI_CUPDRONEHARDWARESETUP_H_
#define CUPDRONEAPI_CUPDRONEHARDWARESETUP_H_

#include "cupdroneapi.h"

void cupdroneHardwareSetup(void);

void dbg_print( char *str );

void HardFault_Handler(void);

#endif /* CUPDRONEAPI_CUPDRONEHARDWARESETUP_H_ */
```

일반적으로 이런 시스템은 한번 실행되는 부분, 반복실행되는 부분이 나뉘게 되고, 보통 부팅시 초기화 과정을 한번 실행되는 부분에 집어넣게 된다. 이런 한번 실행되는 부분들을 모아둔 것이 cupdroneHardwareSetup 이다. 마음같아서는 안에 있는 내용물들도 전부 cpp화 해버리고 싶으나, 보면 뒷목이 아파서(;;;) 하려다 관뒀다. 

내용물은 cupdroneHardwareSetup.cpp 를 확인하시길

이제부터는 Cupdrone의 기존 소스를 그대로 이용하거나, 약간 수정해서 API 처럼 사용할 것이다. 

### main.cpp

```cpp
#include "cupdroneHardwareSetup.h"

#include "modeController.h"
#include "commandParser.h"
#include "estimation.h"
#include "attitudeMode.h"

//-- main
//
int main(void)
{
	cupdroneHardwareSetup();

	commandParser* cmd = commandParser::getInstance();
	modeController* mode = modeController::getInstance();
	estimation* esti = estimation::getInstance();

    while(1)
    {
    	cmd->process(3500); //3.5ms
    	esti->process(3500); //3.5ms

    	mode->process(3500); //3.5ms
    }
}
```

main 파일은 원래 초기화 코드와 RTOS를 이용한 쓰래드 코드가 들어있었지만, 본인이 그닥 필요하다고 느끼지 않아 RTOS 관련 코드는 날려버렸다. 초기화 코드는 cupdroneHardwareSetup 함수로 한번에 해결했다. 위 알수없는 포인터와 process 라는 녀석들은 차후 다루기로,,,