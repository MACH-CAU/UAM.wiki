-비행체의 구동부 (motor&프롭)은 잠재적 위험요소입니다.

-이러한 사고발생을 감소하기 위해, PX4에서 비행체 요소의 전원을 공급하는 명확한 상태를 다음과 같이 나타내고 있습니다.
	* Disarmed: 모터나 액추에이터에 어떠한 전원공급이 없는 상태
	* Pre-armed: 모터/프롭이 잠겨 있지만, 위험하지 않은 전자장치는 전원이 공급되는 상태
	* Armed: 모터/프롭을 포함하여 Vtol장치에 모든 전원이 공급된 상태.(모터와 프롭이 돌아가기 때문에 위험)
(Ground station에서는 Pre-armed된 장치를 disarmed로 표시할 수 있습니다. 비록 기술적으로 Pre-armed 장치 상태가 기술적으로 정확하지는 않으나, “안전”) 

사용자는 VTOL에 있는 Safety Switch(선택 사항)와 arming switch/button, arming gesture, 또는 ground controller의 MAVLink 명령을 사용하여 이들 상태를 제어할 수 있습니다:
	* Safety Switch: 비행체는 비행체가 armed 전에 반드시 작동해야 하는 제어장치로. 구성에 따라 prearming을 막을 수도 있습니다. 이 스위치는 거의 항상 Pixhawk GPS1 포트에 연결된 GPS 모듈에 buzzer 및 UI LED와 함께 통합되어 있으나, 별도의 물리적 구성요소일 수도 있습니다. 스위치는 기본적으로 비활성화될 수 있지만, 이는 특정 비행 컨트롤러와 기체 구성에 따라 달라집니다. CBRK_IO_SAFE 매개변수를 사용하여 스위치를 비활성화하거나 활성화할 수 있습니다. 
	 
	* Arming Switch는 RC 컨트롤러의 스위치 또는 버튼으로, 비행체를 arming하고 모터를 구동하는 데 사용할 수 있습니다(단, 안전 스위치로 arming을 방지하지는 않습니다).
        * (Arming gesture는 RC 컨트롤러의 스틱 움직임으로 arming switch의 대안이 될 수 있습니다.)-> 이번 조사에서 제외된 내용
	* MAVLink command는 ground control station에서 비행체의 arm/disarm을 위해 전송할 수 있습니다.
	* PX4는 또한 만약 비행체가 arming 후 일정 시간 내에 이륙하지 않거나, 착륙 후 수동으로 disarming 되지 않으면 자동적으로 diarm 됩니다.
	* PX4는 QGroundControl의 파라미터 편집기https://docs.px4.io/main/en/advanced_config/parameters.html 를 통해 편집할 수 있는 파라미터를 사용하여 pre arming, arming, disarming의 동작 방식을 구성할 수 있도록 합니다.
	* TIP: Arming/disarming parameters can be found in [Parameter Reference > Commander](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#commander) (search for COM_ARM_* and COM_DISARM_*).

**Arming Button/Switch**
Arming button 또는 “momentary switch”는 gesture-based arming대신에 arm/disarm 트리거로 구성할 수 있습니다. (arming switch 설정 시 arming gesture가 비활성화됩니다) 버튼(스위치)는 arm과 disarm을 하기 위해 1초정도 눌러야 합니다. (추가적으로 two-position 스위치 방식은 각각 arming/disarming으로 사용 가능하지만 주로 레이싱 드론용으로 추천되는 방식이다.)
스위치 또는 버튼은 RC_MAP_ARM_SW를 사용하여 할당(및 활성화)되며, 스위치 "타입"은 COM_ARM_SWISBTN을 사용하여 구성됩니다.

RC_MAP_ARM_SW: RC arm switch 채널 (기본은 0 – 미할당) 특정 RC 채널(버튼/스위치)를 할당하게 되면 stick gesture 대신 arming에 사용됩니다. 
	* 즉, stick gesture는 비활성화 됩니다. 
	* 이 설정은 RC 컨트롤러에 적용됩니다. QGroundControl을 통해 연결된 조이스틱 컨트롤러에는 적용되지 않습니다.
   
COM_ARM_SWISBTN: Arm 스위치는 순간적인 버튼이다.
	* 0: Arm 스위치는 스위치 전환 시 arm/disarm 명령이 전송되는 2-position 스위치입니다.
	* 1: Arm 스위치는 설정된 시간 동안 버튼을 누른 후 arm/disarm 명령이 전송되는 버튼 또는 순간적인 버튼입니다(COM_RC_ARM_HYST).
	* 스위치는 QGroundControl [Flight Mode](https://docs.px4.io/main/en/config/flight_mode.html) 설정의 일부로도 설정할 수 있습니다.

**Pre-Arm Checks**
사고를 줄이기 위해서 비행체는 특정 조건이 충족시에만 arm이 허용됩니다. Arming은 다음과 같은 경우에 막아집니다.
	* 비행체가 “healthy(정상작동)”한 상태가 아닌 경우. 예를 들어 calibration을 하지 않았거나, 센서 오류가 보고된 경우
	* 비행체에 작동하지 않은 safety switch가 있는 경우(앞서 언급했듯이 safety 스위치가 작동되야 arming 가능)
	* 비행체의 remote ID가 unhealthy(신뢰할 수 없음)혹은 준비되지 않은 상태일 경우
	* VTOL장치의 경우 고정익 모드여야 한다.([by default](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#CBRK_VTOLARMING)).
	* 현재 모드는 적절한 global position추정이 필요하지만 비행체에 GPS lock은 없어야 한다.
	* 추가 정보 (see [arming/disarming safety settings](https://docs.px4.io/main/en/config/safety.html#arming-disarming-settings) for more information)
현재 실패의 확인은 QGroundControl(v4.2.0 이상) [Arming Check Report](https://docs.px4.io/main/en/flying/pre_flight_checks.html#qgc-arming-check-report) (see also [Fly View > Arming and Preflight Checks](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/fly_view/fly_view.md#arm)).에서 확인이 가능합니다.
- 내부적으로 PX4는 10Hz에서 arming check을 실행합니다. 실패한 check list가 유지되며, list가 변경되면 PX4는 [Events interface](https://docs.px4.io/main/en/concept/events_interface.html)를 사용하여 현재 list을 보냅니다(emit). GCS가 연결될 때도 list가 전송됩니다. 사실상 GCS는 disarmed될때와 armed될 때에도 prearm의 상태를 즉시 check할 수 있습니다. 또한 PX4는 [SYS_STATUS](https://mavlink.io/en/messages/common.html#SYS_STATUS) message (see [MAV_SYS_STATUS_SENSOR](https://mavlink.io/en/messages/common.html#MAV_SYS_STATUS_SENSOR)). 내부 arming check 정보를 부분 집합으로 보냅니다(emit).

-개발자를 위한 implementation note(코드 구현)
The client implementation is in [libevents](https://github.com/mavlink/libevents):
•	[libevents > Event groups](https://github.com/mavlink/libevents#event-groups)
•	[health_and_arming_checks.h](https://github.com/mavlink/libevents/blob/main/libs/cpp/parse/health_and_arming_checks.h)
QGC implementation: [HealthAndArmingCheckReport.cc](https://github.com/mavlink/qgroundcontrol/blob/master/src/MAVLink/LibEvents/HealthAndArmingCheckReport.cc).
-참고 Remote ID
Remote ID는 일본, 미국, 유럽 연합의 UAV에 대한 정부의 의무 기술로, UAV와 다른 항공기 간의 안전한 공역 공유를 가능하게 합니다. 명세서에서는 UAV가 다음과 같은 데이터를 방송하도록 요구합니다: 실시간 위치/고도, 일련번호, 운영자 ID/위치, 상태 등.

PX4는 FAA 표준 원격 ID 규칙을 대상으로 하는 원격 ID 모듈과 함께 작동합니다. 이들은 차량에 통합되도록 설계되었으며, 자동 조종 장치에서 제공하는 ID, 위치 및 기타 정보를 사용하여 개방형 드론 ID 메시지(개방형 드론 ID는 원격 ID의 오픈 소스 구현)를 방송합니다. "표준 규칙" 모듈은 자동 조종 장치와 통신하지 않는 통합 GPS가 있는 독립형 모듈인 "방송 규칙" 모듈보다 덜 제한적인 작동을 가능하게 합니다