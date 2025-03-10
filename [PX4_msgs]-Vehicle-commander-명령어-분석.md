- px4_msgs 에 내장되어있는 변수 분석
- https://mavlink.io/en/messages/common.html#mav_commands 참고하면서 작성함.(코드가 MAVlink기반으로 작성된 것으로 보임.)

##### VEHICLE_CMD_NAV_WAYPOINT (16)
- navigate to mission

| param            | description                                                                                                                                                       | values | units |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | ----- |
| 1(hold)          | hold time(decimal)                                                                                                                                                | min:0  | s     |
| 2(accept radius) | Acceptance radius (if the sphere with this radius is hit, the waypoint counts as reached)                                                                         | min:0  | m     |
| 3(pass radius)   | 0 to pass through the WP, if > 0 radius to pass by WP. Positive value for clockwise orbit, negative value for counter-clockwise orbit. Allows trajectory control. |        | m     |
| 4(yaw)           | Desired yaw angle at waypoint (rotary wing). NaN to use the current system yaw heading mode (e.g. yaw towards next waypoint, yaw to home, etc.).                  |        | deg   |
| 5(latitude)      | latitude                                                                                                                                                          |        |       |
| 6(longitude)     | longitude                                                                                                                                                         |        |       |
| 7(altitude)      | altitude                                                                                                                                                          |        | m     |

##### VEHICLE_CMD_NAV_LOITER_UNLIM (17)
- Loiter around this waypoint an unlimited amount of time

| param        | description                                       | units |
| ------------ | ------------------------------------------------- | ----- |
| 1            | -                                                 |       |
| 2            | -                                                 |       |
| 3(radius)    | radius around mission, CW when positive, else CCW | m     |
| 4(yaw)       | desired yaw angle                                 | deg   |
| 5(latitiude) | latitude                                          |       |
| 6(longitude) | longitude                                         |       |
| 7(altitude)  | altitude                                          | m     |

##### VEHICLE_CMD_NAV_LOITER_TURNS (18)
- loiter around this mission for 'n' turns

| param        | description                                       | values  | units |
| ------------ | ------------------------------------------------- | ------- | ----- |
| 1(turns)     | number of turns                                   | min : 0 |       |
| 2            | -                                                 |         |       |
| 3(radius)    | radius around mission, CW when positive, else CCW |         | m     |
| 4(yaw)       | desired yaw angle                                 |         | deg   |
| 5(latitude)  | latitude                                          |         |       |
| 6(longitude) | longitude                                         |         |       |
| 7(altitude)  | altitude                                          |         | m     |

##### VEHICLE_CMD_NAV_LOITER_TIME (19)
- loiter around this mission for 'n' seconds

| param        | description                                       | values  | units |
| ------------ | ------------------------------------------------- | ------- | ----- |
| 1(time)      | seconds(decimal)                                  | min : 0 | sec   |
| 2            | -                                                 |         |       |
| 3(radius)    | radius around mission, CW when positive, else CCW |         | m     |
| 4(yaw)       | desired yaw angle                                 |         | deg   |
| 5(latitude)  | latitude                                          |         |       |
| 6(longitude) | longitude                                         |         |       |
| 7(altitude)  | altitude                                          |         | m     |

##### VEHICLE_CMD_NAV_RETURN_TO_LAUNCH (20)
- return to launch location

| param | description | units |
| ----- | ----------- | ----- |
| 1     | -           |       |
| 2     | -           |       |
| 3     | -           |       |
| 4     | -           |       |
| 5     | -           |       |
| 6     | -           |       |
| 7     | -           |       |

##### VEHICLE_CMD_NAV_LAND (21)
- land at location

| param        | description       | units |
| ------------ | ----------------- | ----- |
| 1            | -                 |       |
| 2            | -                 |       |
| 3            | -                 |       |
| 4(yaw)       | desired yaw angle | deg   |
| 5(latitude)  | latitude          |       |
| 6(longitude) | longitude         |       |
| 7(altitude)  | altitude          | m     |

##### VEHICLE_CMD_NAV_TAKEOFF (22)
- takeoff from ground / hand

| param        | description                                                             | units |
| ------------ | ----------------------------------------------------------------------- | ----- |
| 1(pitch)     | minimum pitch(if airspeed sensor present), desired pitch without sensor | deg   |
| 2            | -                                                                       |       |
| 3            | -                                                                       |       |
| 4(yaw)       | yaw angle(if magnetometer present), ignored without magnetometer        | deg   |
| 5(latitude)  | latitude                                                                |       |
| 6(longitude) | longitude                                                               |       |
| 7(altitude)  | altitude                                                                | m     |

##### VEHICLE_CMD_NAV_PRECLAND (23)
- attempt a precision landing
- 코드 상에 parameter 존재하지 않음. 찾아봐야 할 듯?

##### VEHICLE_CMD_DO_ORBIT (34)
- start orbiting on the circumference of a circle defined by the parameters
- param3 자리에 밑에 서술할 parameter number를 작성할 것
- <span style="color:red">공식 문서 상에서 사용하는 것을 권장하지 않음</span>

| param        | description          | units |
| ------------ | -------------------- | ----- |
| 1(radius)    | radius of the circle | m     |
| 2(velocity)  | tangential velocity  | m/s   |
| 3(yaw)       | yaw behavior         |       |
| 4            | -                    |       |
| 5(latitude)  | latitude             |       |
| 6(longitude) | longitude            |       |
| 7(altitude)  | altitude             | m     |
- yaw bahavior(param 3)

| value | description                                       |
| ----- | ------------------------------------------------- |
| 0     | vehicle front points to the center                |
| 1     | vehicle front holds heading when message received |
| 2     | yaw uncontrolled                                  |
| 3     | vehicle front follows flight path                 |
| 4     | yaw controlled by RC input                        |
| 5     | vehicle useds current yaw bahaviour               |

##### VEHICLE_CMD_DO_FIGUREEIGHT (35)
- flying on the outline of a figure eight defined by the parameters.


| param        | description  | units |
| ------------ | ------------ | ----- |
| 1(radius)    | major radius | m     |
| 2(radius)    | minor radius | m     |
| 3(velocity)  | velocity     | m/s   |
| 4            | orientation  |       |
| 5(latitude)  | latitude     |       |
| 6(longitude) | longitude    |       |
| 7(altitude)  | altitude     | m     |

##### VEHICLE_CMD_NAV_ROI (80)
- set the region of interest(ROI) for a sensor set or the vehicle itself. It can be used by the vehicles control system to control the vehicle attitude and the attitude of various sensors such as cameras.
- 자세한 것은 MAVlink 공식 문서 참고할 것

| param        | description                                          | values                                                        |
| ------------ | ---------------------------------------------------- | ------------------------------------------------------------- |
| 1(ROI mode)  | region of interest mode                              | [MAV_ROI](https://mavlink.io/en/messages/common.html#MAV_ROI) |
| 2(WP index)  | mission index/target ID                              | min : 0                                                       |
| 3(ROI index) | ROI index(allows a vehicle to manage multiple ROI's) | min : 0                                                       |
| 4            | -                                                    |                                                               |
| 5(x)         | the location of the fixed ROI                        |                                                               |
| 6(y)         |                                                      |                                                               |
| 7(z)         |                                                      |                                                               |

##### VEHICLE_CMD_NAV_PATHPLANNING (81)
- control autonomous path planning on the MAV.

| param          | description                                                                                                                                                         | units |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| 1(local ctrl)  | 0: Disable local obstacle avoidance / local path planning (without resetting map), 1: Enable local path planning, 2: Enable and reset local path planning           |       |
| 2(global ctrl) | 0: Disable full path planning (without resetting map), 1: Enable, 2: Enable and reset map/occupancy grid, 3: Enable and reset planned route, but not occupancy grid |       |
| 3              | -                                                                                                                                                                   |       |
| 4(yaw)         | yaw angle at goal                                                                                                                                                   | deg   |
| 5(latitude)    | latitude of goal                                                                                                                                                    |       |
| 6(longitude)   | longitude of goal                                                                                                                                                   |       |
| 7(altitude)    | altitude of goal                                                                                                                                                    |       |

##### VEHICLE_CMD_NAV_VTOL_TAKEOFF (84)
- takeoff from ground / hand and transition to fixed wing

| param        | description                                                             | units |
| ------------ | ----------------------------------------------------------------------- | ----- |
| 1(pitch)     | minimum pitch(if airspeed sensor present), desired pitch without sensor |       |
| 2            | -                                                                       |       |
| 3            | -                                                                       |       |
| 4(yaw)       | yaw angle(if magnetometer present), ignored without magnetometer        | deg   |
| 5(latitude)  | latitude                                                                |       |
| 6(longitude) | longitude                                                               |       |
| 7(altitude)  | altitude                                                                |       |

##### VEHICLE_CMD_NAV_VTOL_LAND (85)
- Transition to MC and land at location
- MC가 무엇인지 모르겠음. Manual Control 일지도?

| param        | description       | units |
| ------------ | ----------------- | ----- |
| 1            | -                 |       |
| 2            | -                 |       |
| 3            | -                 |       |
| 4(yaw)       | desired yaw angle | deg   |
| 5(latitude)  | latitude          |       |
| 6(longitude) | longitude         |       |
| 7(altitude)  | altitude          |       |

##### VEHICLE_CMD_NAV_GUIDED_LIMITS (90)
- set limits for external control
- ***value 0 means no limits(can be applied any parameters)***

| param               | description                                                                                                        | units |
| ------------------- | ------------------------------------------------------------------------------------------------------------------ | ----- |
| 1(timeout)          | maximum time that external controller will be allowed to control vehicle.                                          | sec   |
| 2(min altitude)     | absolute minimum altitude, if the vehicle moves below this value, command will be aborted & mission will continue. | m     |
| 3(max altitude)     | absolute altitude max, if vehicle moves above this value, command will be aborted & mission will continue.         | m     |
| 4(horizontal limit) | horizontal move limit, if vehicle moves more than this value, command will be aborted & mission will continue.     | m     |
| 5                   | -                                                                                                                  |       |
| 6                   | -                                                                                                                  |       |
| 7                   | -                                                                                                                  |       |

##### VEHICLE_CMD_NAV_GUIDED_MASTER (91)
- set ID of master controller

| param        | description  |
| ------------ | ------------ |
| 1(system)    | system ID    |
| 2(component) | component ID |
| 3            | -            |
| 4            | -            |
| 5            | -            |
| 6            | -            |
| 7            | -            |

##### VEHICLE_CMD_NAV_DELAY (93)
- Delay the next navigation command a number of seconds or until a specified time
- 일정 시간동안 다음에 수행할 navigation command를 delay시켜주는 명령어인 듯

| param     | description                                   | values                 | units |
| --------- | --------------------------------------------- | ---------------------- | ----- |
| 1(delay)  | delay in sec(-1 to enable time-of-day fields) | min: -1 inc: 1         | s     |
| 2(hour)   | hour (24h format, UTC, -1 to ignore)          | min: -1 max: 23 inc: 1 |       |
| 3(minute) | minute (24h format, UTC, -1 to ignore)        | min: -1 max: 59 inc: 1 |       |
| 4(second) | second (24h format, UTC, -1 to ignore)        | min: -1 max: 59 inc: 1 |       |
| 5         | -                                             |                        |       |
| 6         | -                                             |                        |       |
| 7         | -                                             |                        |       |

##### VEHICLE_CMD_NAV_LAST (95)
- NOP - This command is only used to mark the upper limit of the NAV/ACTION commands in the enumeration
- 마킹하는 용도의 명령어인 것 같음

| param | description |
| ----- | ----------- |
| 1     | -           |
| 2     | -           |
| 3     | -           |
| 4     | -           |
| 5     | -           |
| 6     | -           |
| 7     | -           |

##### VEHICLE_CMD_CONDITION_DELAY (112)
- Delay mission state machine
- 93번 명령어와 달리 mission state 상태인 기체를 몇 초 동안 정지하는 것 같음

| param    | description      | units |
| -------- | ---------------- | ----- |
| 1(delay) | delay in seconds | sec   |
| 2        | -                |       |
| 3        | -                |       |
| 4        | -                |       |
| 5        | -                |       |
| 6        | -                |       |
| 7        | -                |       |

##### VEHICLE_CMD_CONDITION_CHANGE_ALT (113)
- Ascend/descend at rate.  Delay mission state machine until desired altitude reached.
- 고도 바꾸는 동안 mission은 delay됨.

| param       | description           | units |
| ----------- | --------------------- | ----- |
| 1(rate)     | descend / ascend rate | m/s   |
| 2           | -                     |       |
| 3           | -                     |       |
| 4           | -                     |       |
| 5           | -                     |       |
| 6           | -                     |       |
| 7(altitude) | finish altitude       | m     |

##### VEHICLE_CMD_CONDITION_DISTANCE (114)
- Delay mission state machine until within desired distance of next NAV point.
- 다음 navigation 지점으로부터 정한 거리 내에 있을 때까지 mission delay 시킴.

| param       | description | units |
| ----------- | ----------- | ----- |
| 1(distance) | distance    | m     |
| 2           | -           |       |
| 3           | -           |       |
| 4           | -           |       |
| 5           | -           |       |
| 6           | -           |       |
| 7           | -           |       |

##### VEHICLE_CMD_CONDITION_YAW (115)
- reach a certain target angle
- absolute angle(north: 0), relative angle(initial state: 0) 모드 설정 후 사용할 것.

| param            | description                                                                                           | values          | units |
| ---------------- | ----------------------------------------------------------------------------------------------------- | --------------- | ----- |
| 1(angle)         | target angle, Absolute angles: 0 is north. Relative angle: 0 is initial yaw. Direction set by param3. | min: 0 max: 360 | deg   |
| 2(angular speed) | angular speed                                                                                         | min: 0          | deg/s |
| 3(direction)     | -1 : CCW, 1 : CW                                                                                      | -1, 1           |       |
| 4(mode)          | 0 : absolute angle mode, 1 : relative angle mode                                                      | 0, 1            |       |
| 5                | -                                                                                                     |                 |       |
| 6                | -                                                                                                     |                 |       |
| 7                | -                                                                                                     |                 |       |

##### VEHICLE_CMD_CONDITION_LAST (159)
- NOP - This command is only used to mark the upper limit of the CONDITION commands in the enumeration
- 95번 명령어와 비슷하게 marking 용도인 듯. 그러나 CONDITION command만 적용되는 것 같음.

| param | description |
| ----- | ----------- |
| 1     | -           |
| 2     | -           |
| 3     | -           |
| 4     | -           |
| 5     | -           |
| 6     | -           |
| 7     | -           |

##### VEHICLE_CMD_CONDITION_GATE (4501)
- wait until passing a threshold
- 뭔 기능인지 잘 모르겠음... 조사 필요

| param        | description                                    |
| ------------ | ---------------------------------------------- |
| 1            | 2D coord mode, 0 : orthogonal to planned route |
| 2            | altitude mode, 0 : ignore altitude             |
| 3            | -                                              |
| 4            | -                                              |
| 5(latitude)  | latitude                                       |
| 6(longitude) | longitude                                      |
| 7(altitude)  | altitude                                       |

##### VEHICLE_CMD_DO_SET_MODE (176)
- set system mode
- 아래 mode의 value값을 이용하여 기체의 mode를 설정할 것.

| param   | description               | values                                         |
| ------- | ------------------------- | ---------------------------------------------- |
| 1(mode) | mode, defined by MAV_MODE | 0, 64, 66, 80, 88, 92, 192, 194, 208, 216, 220 |
| 2       | -                         |                                                |
| 3       | -                         |                                                |
| 4       | -                         |                                                |
| 5       | -                         |                                                |
| 6       | -                         |                                                |
| 7       | -                         |                                                |
- mode value 값은 다음과 같음.

| value | description                                                                                                                                     | name                                                                                                  |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| 0     | System is not ready to fly, booting, calibrating, etc. No flag is set.(preflight)                                                               | [MAV_MODE_PREFLIGHT](https://mavlink.io/en/messages/common.html#MAV_MODE_PREFLIGHT)                   |
| 64    | system is allowed to be active, under manual(RC) control, no stabilization                                                                      | [MAV_MODE_MANUAL_DISARMED](https://mavlink.io/en/messages/common.html#MAV_MODE_MANUAL_DISARMED)       |
| 66    | UNDEFINED mode. This solely depends on the autopilot - use with caution, intended for developers only.                                          | [MAV_MODE_TEST_DISARMED](https://mavlink.io/en/messages/common.html#MAV_MODE_TEST_DISARMED)           |
| 80    | System is allowed to be active, under assisted RC control.                                                                                      | [MAV_MODE_STABILIZE_DISARMED](https://mavlink.io/en/messages/common.html#MAV_MODE_STABILIZE_DISARMED) |
| 88    | System is allowed to be active, under autonomous control, manual setpoint                                                                       | [MAV_MODE_GUIDED_DISARMED](https://mavlink.io/en/messages/common.html#MAV_MODE_GUIDED_DISARMED)       |
| 92    | System is allowed to be active, under autonomous control and navigation (the trajectory is decided onboard and not pre-programmed by waypoints) | [MAV_MODE_AUTO_DISARMED](https://mavlink.io/en/messages/common.html#MAV_MODE_AUTO_DISARMED)           |
| 192   | System is allowed to be active, under manual (RC) control, no stabilization                                                                     | [MAV_MODE_MANUAL_ARMED](https://mavlink.io/en/messages/common.html#MAV_MODE_MANUAL_ARMED)             |
| 194   | UNDEFINED mode. This solely depends on the autopilot - use with caution, intended for developers only.                                          | [MAV_MODE_TEST_ARMED](https://mavlink.io/en/messages/common.html#MAV_MODE_TEST_ARMED)                 |
| 208   | System is allowed to be active, under assisted RC control.                                                                                      | [MAV_MODE_STABILIZE_ARMED](https://mavlink.io/en/messages/common.html#MAV_MODE_STABILIZE_ARMED)       |
| 216   | System is allowed to be active, under autonomous control, manual setpoint                                                                       | [MAV_MODE_GUIDED_ARMED](https://mavlink.io/en/messages/common.html#MAV_MODE_GUIDED_ARMED)             |
| 220   | System is allowed to be active, under autonomous control and navigation (the trajectory is decided onboard and not pre-programmed by waypoints) | [MAV_MODE_AUTO_ARMED](https://mavlink.io/en/messages/common.html#MAV_MODE_AUTO_ARMED)                 |

##### VEHICLE_CMD_DO_JUMP (177)
- Jump to the desired command in the mission list. Repeat this action only the specified number of times
- sequence number를 쓰는 것을 보니 mission list에 각각 number가 할당되는 것 같음.(몇번 명령어, 이런식으로)
- repeat count는 말 그대로 반복 횟수인 듯.

| param | description     | values        |
| ----- | --------------- | ------------- |
| 1     | sequence number | min: 0 inc: 1 |
| 2     | repeat count    | min: 0 inc: 1 |
| 3     | -               |               |
| 4     | -               |               |
| 5     | -               |               |
| 6     | -               |               |
| 7     | -               |               |

##### VEHICLE_CMD_DO_CHANGE_SPEED (178)
- change speed and/or throttle set points.
- value persists until it is overridden or there is a mode change.
- 값을 수정하거나 mode를 바꾸기 전까지 값이 그대로 유지됨.

| param         | description                                                                     | values     | units |
| ------------- | ------------------------------------------------------------------------------- | ---------- | ----- |
| 1(speed type) | set speed type, 0: air speed, 1: ground speed, 2: climb speed, 3: descend speed | 0, 1, 2, 3 |       |
| 2(speed)      | Speed (-1 indicates no change)                                                  | min: -1    | m/s   |
| 3(throttle)   | Throttle (-1 indicates no change)                                               | min: -1    | %     |
| 4             | -                                                                               |            |       |
| 5             | -                                                                               |            |       |
| 6             | -                                                                               |            |       |
| 7             | -                                                                               |            |       |

##### VEHICLE_CMD_DO_SET_HOME (179)
- change the home location either to the current location or a specified location.
- initial home position is the default position, which is set automatically during takeoff.
- mode 1로 설정할 때 좌표 값을 직접 입력해야 하는 지 확인 필요.

| param        | description                                        | values | units |
| ------------ | -------------------------------------------------- | ------ | ----- |
| 1(mode)      | 1: use current location, 0: use specified location | 0, 1   |       |
| 2            | -                                                  |        |       |
| 3            | -                                                  |        |       |
| 4            | -                                                  |        |       |
| 5(latitude)  | latitude                                           |        |       |
| 6(longitude) | longitude                                          |        |       |
| 7(altitude)  | altitude                                           |        | m     |

##### VEHICLE_CMD_DO_SET_PARAMETER (180)
- set a system parameter.
- <span style="color:red">parameter에 대해 깊게 알고 있어야 함. 어설프게 사용하지 말 것</span>

| param     | description      | value  |
| --------- | ---------------- | ------ |
| 1(number) | parameter number | min: 0 |
| 2(value)  | parameter value  |        |
| 3         | -                |        |
| 4         | -                |        |
| 5         | -                |        |
| 6         | -                |        |
| 7         | -                |        |

##### VEHICLE_CMD_DO_SET_RELAY (181)
- set a relay to a condition
- 뭔지 잘 모르겠음. 반복 실행 느낌인 것 같기도...

| param       | description   | values |
| ----------- | ------------- | ------ |
| 1(instance) | relay number  | min: 0 |
| 2(setting)  | 1: on, 0: off |        |
| 3           | -             |        |
| 4           | -             |        |
| 5           | -             |        |
| 6           | -             |        |
| 7           | -             |        |

##### VEHICLE_CMD_DO_REPEAT_RELAY (182)
- Cycle a relay on and off for a desired number of cycles with a desired period.
- 설정한 relay를 몇 번 반복할건지에 대한 명령어

| param       | description  | values | units |
| ----------- | ------------ | ------ | ----- |
| 1(instance) | relay number | min: 0 |       |
| 2(count)    | cycle count  | min: 1 |       |
| 3(time)     | cycle time   | min: 0 | sec   |
| 4           | -            |        |       |
| 5           | -            |        |       |
| 6           | -            |        |       |
| 7           | -            |        |       |

##### VEHICLE_CMD_DO_REPEAT_SERVO (184)
- cycle a between its nominal setting and a desired PWM for a desired number of cycles with a desired period.
- 뭔지 모르겠음.

| param       | description            | values | units    |
| ----------- | ---------------------- | ------ | -------- |
| 1(instance) | servo number           | min: 0 |          |
| 2(PWM)      | Pulse Width Modulation | min: 0 | microsec |
| 3(cycle)    | cycle count            | min: 1 |          |
| 4(time)     | cycle time             | min: 0 | sec      |
| 5           | -                      |        |          |
| 6           | -                      |        |          |
| 7           | -                      |        |          |

##### VEHICLE_CMD_DO_FLIGHTTERMINATION (185)
- terminate flight immediately.
- 명령어 실행 후 RC, 다른 input 모두 무시됨
- 명령어 실행 후 safety 기능이 동작됨.(사용자 임의로 동작 편집 가능한지는 추가 조사 필요)
- param1 에 0을 집어넣으면 명령어 바로 실행(0.5보다 작은 값을 넣으면 바로 실행 됨.)

| param        | description                                      | values         |
| ------------ | ------------------------------------------------ | -------------- |
| 1(terminate) | termination activated if value is lower than 0.5 | min: 0, max: 1 |
| 2            | -                                                |                |
| 3            | -                                                |                |
| 4            | -                                                |                |
| 5            | -                                                |                |
| 6            | -                                                |                |
| 7            | -                                                |                |

##### VEHICLE_CMD_DO_CHANGE_ALTITUDE (186)
- set the vehicle to loiter mode and change the altitude to specified value.
- 고도 바꿀 때 회전익 mode로 변환 후 고도 수정
- 바꾸는 고도의 좌표계를 설정해야함. param2에 MAV_FRAME 에 나와있는 변수 값을 입력해주면 해당 좌표계로 고도 값을 변경해줌.

| param       | description           | values                                                            | units |
| ----------- | --------------------- | ----------------------------------------------------------------- | ----- |
| 1(altitude) | altitude              |                                                                   | m     |
| 2(frame)    | frame of new altitude | [MAV_FRAME](https://mavlink.io/en/messages/common.html#MAV_FRAME) |       |
| 3           | -                     |                                                                   |       |
| 4           | -                     |                                                                   |       |
| 5           | -                     |                                                                   |       |
| 6           | -                     |                                                                   |       |
| 7           | -                     |                                                                   |       |

##### VEHICLE_CMD_DO_SET_ACTUATOR (187)
- sets actuators to a desired value.
- 뭔 기능인지 모르겠음. actuator의 값을 바꾼다고 했는데 각도를 바꾸는 건지 회전 속도를 바꾸는 건지 나와있지 않음. 코드 뜯어봐야 할 듯
- 모든 param 값은 (-1, 1) 사이의 값을 가짐. 무시하고 싶을 때 'NaN' 값을 사용할 것.

| param         | description           | values |
| ------------- | --------------------- | ------ |
| 1(actuator 1) | 1 value               |        |
| 2(actuator 2) | 2 value               |        |
| 3(actuator 3) | 3 value               |        |
| 4(actuator 4) | 4 value               |        |
| 5(actuator 5) | 5 value               |        |
| 6(actuator 6) | 6 value               |        |
| 7(index)      | index of actuator set |        |

##### VEHICLE_CMD_DO_LAND_START (189)
- mission command to perform a landing.
- 착륙 관련 임무가 시작되는 위치를 autopilot에 알려주는 역할을 함.(marker 역할이라고 함.)
- 위도, 경도 값을 입력하면 해당 좌표에 가장 가까운 착륙 지점이 사용됨.(위도, 경도 값은 선택사항, 안써도 무방함)

| param        | description | units |
| ------------ | ----------- | ----- |
| 1            | -           |       |
| 2            | -           |       |
| 3            | -           |       |
| 4            | -           |       |
| 5(latitude)  | latitude    |       |
| 6(longitude) | longitude   |       |
| 7            | -           |       |

##### VEHICLE_CMD_DO_GO_AROUND (191)
- mission command to safely abort an autonomous landing.
- 특정 고도 이상에서 자동 착륙을 무시하는 건지 특정 고도 이하에서 무시하는 건지 확인 필요

| param       | description | units |
| ----------- | ----------- | ----- |
| 1(altitude) | altitude    | m     |
| 2           | -           |       |
| 3           | -           |       |
| 4           | -           |       |
| 5           | -           |       |
| 6           | -           |       |
| 7           | -           |       |

##### VEHICLE_CMD_DO_REPOSITION (192)
- reposition the vehicle to a specific <span style="color:red">WGS84 </span>global position.
- mission에서 사용하고 싶으면 'VEHICLE_CMD_NAV_WAYPOINT (16)' 을 사용할 것.
- <span style="color:red"> param2 변수 값은 1만 존재하는 것 같음. 명령어 사용 시 param2에는 고정적으로 '1' 사용해야할 듯? </span>

| param        | description                | values                                                                                        | units |
| ------------ | -------------------------- | --------------------------------------------------------------------------------------------- | ----- |
| 1(speed)     | ground speed               | min: -1                                                                                       | m/s   |
| 2(Bitmask)   | bitmask                    | [MAV_DO_REPOSITION_FLAGS](https://mavlink.io/en/messages/common.html#MAV_DO_REPOSITION_FLAGS) |       |
| 3(radius)    | Loiter of radius for plane |                                                                                               | m     |
| (yaw)        | yaw                        |                                                                                               | deg   |
| 5(latitude)  | latitude                   |                                                                                               |       |
| 6(longitude) | longitude                  |                                                                                               |       |
| 7(altitude)  | altitude                   |                                                                                               |       |

##### VEHICLE_CMD_DO_PAUSE_CONTINUE (193)
- code에는 부연 설명 존재하지 않음.
- (MAVLink) if in a GPS controlled position mode, hold the current position or continue.
- <span style = "color:red">code에 param관련 설명 존재하지 않음.</span>

##### VEHICLE_CMD_DO_SET_ROI_LOCATION (195)
- sets the region of interest(ROI) to a location.
- This can then be used by the vehicle's control system to control the vehicle attitude and the attitude of various sensors such as cameras.

| 1            | -         |       |
| ------------ | --------- | ----- |
| 2            | -         |       |
| 3            | -         |       |
| 4            | -         |       |
| 5(latitude)  | latitude  | degE7 |
| 6(longitude) | longitude | degE7 |
| 7(altitude)  | altitude  | m     |

##### VEHICLE_CMD_DO_SET_ROI_WPNEXT_OFFSET (196)
- Sets the region of interest (ROI) to be toward next waypoint, with optional pitch/roll/yaw offset.
- This can then be used by the vehicles control system to control the vehicle attitude and the attitude of various sensors such as cameras.
- 관심 영역(ROI)을 다음 경로점으로 설정하는 명령어

| param           | description                     | units |
| --------------- | ------------------------------- | ----- |
| 1               | -                               |       |
| 2               | -                               |       |
| 3               | -                               |       |
| 4               | -                               |       |
| 5(pitch offset) | pitch offset from next waypoint | deg   |
| 6(roll offset)  | roll offset from next waypoint  | deg   |
| 7(yaw offset)   | yaw offset from next waypoint   | deg   |

##### VEHICLE_CMD_DO_SET_ROI_NONE (197)
- Cancels any previous ROI command returning the vehicle/sensors to default flight characteristics.
- This can then be used by the vehicles control system to control the vehicle attitude and the attitude of various sensors such as cameras.
- 기존에 지정했던 ROI를 모두 삭제하는 명령어

| param | description |
| ----- | ----------- |
| 1     | -           |
| 2     | -           |
| 3     | -           |
| 4     | -           |
| 5     | -           |
| 6     | -           |
| 7     | -           |

##### VEHICLE_CMD_DO_CONTROL_VIDEO (200)
- Control onboard camera system.
- 온보드 카메라 제어하는 명령어

| param           | description                                                                     | values | units |
| --------------- | ------------------------------------------------------------------------------- | ------ | ----- |
| 1(ID)           | Camera ID (-1 for all)                                                          |        |       |
| 2(Transmission) | Transmission: 0: disabled, 1: enabled compressed, 2: enabled raw                |        |       |
| 3(interval)     | Transmission mode: 0: video stream, >0: single images every n seconds (decimal) |        | s     |
| 4(recording)    | Recording: 0: disabled, 1: enabled compressed, 2: enabled raw                   |        |       |
| 5               | -                                                                               |        |       |
| 6               | -                                                                               |        |       |
| 7               | -                                                                               |        |       |

##### VEHICLE_CMD_DO_SET_ROI (201)
- Sets the region of interest (ROI) for a sensor set or the vehicle itself.
- This can then be used by the vehicles control system to control the vehicle attitude and the attitude of various sensors such as cameras.
- <span style="color:red">별로 쓸모 없어보임.</span> 쓸 필요 있으면 문서 참고할 것.

##### VEHICLE_CMD_DO_MOUNT_CONFIGURE (204)
- Mission command to configure a camera or antenna mount
- 카메라랑 안테나 마운트 구성(?) 관련 명령어인듯. 마운트 상태 설정해주는 명령어일 수도?

| param               | description                                    | values                                                                      |
| ------------------- | ---------------------------------------------- | --------------------------------------------------------------------------- |
| 1(Mode)             | Mount operation mode (see MAV_MOUNT_MODE enum) | [MAV_MOUNT_MODE](https://mavlink.io/en/messages/common.html#MAV_MOUNT_MODE) |
| 2(stabilize roll)   | stabilize roll? (1 = yes, 0 = no)              |                                                                             |
| 3(stabilize pitch)  | stabilize pitch? (1 = yes, 0 = no)             |                                                                             |
| 4(stabilize yaw)    | stabilize yaw? (1 = yes, 0 = no)               |                                                                             |
| 5(roll input mode)  | -                                              |                                                                             |
| 6(pitch input mode) | -                                              |                                                                             |
| 7(yaw input mode)   | -                                              |                                                                             |

##### VEHICLE_CMD_DO_MOUNT_CONTROL (205)
- Mission command to control a camera or antenna mount
- 카메라, 안테나 마운트 제어 관련 명령어

| param           | description                                      | values                                                                      | units |
| --------------- | ------------------------------------------------ | --------------------------------------------------------------------------- | ----- |
| 1(pitch or lat) | pitch or lat in degrees, depending on mount mode |                                                                             | deg   |
| 2(roll or lon)  | roll or lon in degrees depending on mount mode   |                                                                             | deg   |
| 3(yaw or alt)   | yaw or alt (in meters) depending on mount mode   |                                                                             |       |
| 4               | reserved                                         |                                                                             |       |
| 5               | reserved                                         |                                                                             |       |
| 6               | reserved                                         |                                                                             |       |
| 7(Mode)         | MAV_MOUNT_MODE enum value                        | [MAV_MOUNT_MODE](https://mavlink.io/en/messages/common.html#MAV_MOUNT_MODE) |       |

##### VEHICLE_CMD_DO_SET_CAM_TRIGG_DIST (206)
- Mission command to set camera trigger distance for this flight.
- 해당 설정 거리를 초과하면 카메라가 작동되게 하는 명령어, 셔터 스피드도 설정 가능(shutter integration)


| param       | description                      | values | units |
| ----------- | -------------------------------- | ------ | ----- |
| 1(distance) | Camera trigger distance (meters) |        | m     |
| 2(shutter)  | Shutter integration time (ms)    |        | ms    |
| 3           | -                                |        |       |
| 4           | -                                |        |       |
| 5           | -                                |        |       |
| 6           | -                                |        |       |
| 7           | -                                |        |       |

##### VEHICLE_CMD_DO_FENCE_ENABLE (207)
- Mission command to enable the geofence
- geofence(가상 바운더리) 생성하는 명령어

| param     | description                   |
| --------- | ----------------------------- |
| 1(enable) | enable? (0=disable, 1=enable) |
| 2         | -                             |
| 3         | -                             |
| 4         | -                             |
| 5         | -                             |
| 6         | -                             |
| 7         | -                             |

##### VEHICLE_CMD_DO_PARACHUTE (208)
- Mission command to trigger a parachute

| param     | description                                                                         | values                                                                          |
| --------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1(action) | action (0=disable, 1=enable, 2=release, for some systems see PARACHUTE_ACTION enum) | [PARACHUTE_ACTION](https://mavlink.io/en/messages/common.html#PARACHUTE_ACTION) |
| 2         | -                                                                                   |                                                                                 |
| 3         | -                                                                                   |                                                                                 |
| 4         | -                                                                                   |                                                                                 |
| 5         | -                                                                                   |                                                                                 |
| 6         | -                                                                                   |                                                                                 |
| 7         | -                                                                                   |                                                                                 |

##### VEHICLE_CMD_DO_MOTOR_TEST (209)
- motor test command

| param            | description                                                                                                                       | values                                                                                          | units |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----- |
| 1(instance)      | Motor instance number (from 1 to max number of motors on the vehicle).                                                            | min: 1, inc: 1                                                                                  |       |
| 2(throttle type) | throttle type                                                                                                                     | [MOTOR_TEST_THROTTLE_TYPE](https://mavlink.io/en/messages/common.html#MOTOR_TEST_THROTTLE_TYPE) |       |
| 3(throttle)      | throttle value(percentage)                                                                                                        |                                                                                                 |       |
| 4(timeout)       | Timeout between tests that are run in sequence.                                                                                   |                                                                                                 | s     |
| 5(motor count)   | Motor count. Number of motors to test in sequence: 0/1=one motor, 2= two motors, etc. The Timeout (param4) is used between tests. |                                                                                                 |       |
| 6(test order)    | Motor test order.                                                                                                                 | [MOTOR_TEST_ORDER](https://mavlink.io/en/messages/common.html#MOTOR_TEST_ORDER)                 |       |
| 7                | -                                                                                                                                 |                                                                                                 |       |

##### VEHICLE_CMD_DO_INVERTED_FLIGHT (210)
- Change to/from inverted flight.
- 비행체를 뒤집어서 비행하게 하는 명령어

| param       | description                     | values |
| ----------- | ------------------------------- | ------ |
| 1(inverted) | inverted (0=normal, 1=inverted) |        |
| 2           | -                               |        |
| 3           | -                               |        |
| 4           | -                               |        |
| 5           | -                               |        |
| 6           | -                               |        |
| 7           | -                               |        |

##### <span style ="color:green">VEHICLE_CMD_DO_GRIPPER (211)</span>
- Command to operate a gripper
- 이번 UAM 미션에서 사용 가능한 지 알아봐야 할 듯
- code 상에 param 설명 없음. MAVLink 기반으로 작성.

| param       | description               | values                                                                        |
| ----------- | ------------------------- | ----------------------------------------------------------------------------- |
| 1(instance) | gripper instance number   | min: 1, inc: 1                                                                |
| 2(action)   | gripper action to perform | [GRIPPER_ACTIONS](https://mavlink.io/en/messages/common.html#GRIPPER_ACTIONS) |
| 3           | -                         |                                                                               |
| 4           | -                         |                                                                               |
| 5           | -                         |                                                                               |
| 6           | -                         |                                                                               |
| 7           | -                         |                                                                               |

##### VEHICLE_CMD_DO_SET_CAM_TRIGG_INTERVAL (214)
- Mission command to set camera trigger interval for this flight.
- 206번과 뭐가 다른지 모르겠음. 안쓸듯

##### VEHICLE_CMD_DO_MOUNT_CONTROL_QUAT (220)
- Mission command to control a camera or antenna mount, using a quaternion as reference.
- (x,y,z,w)좌표계를 통해 마운트를 조종하는 명령어

| param | description                                 |
| ----- | ------------------------------------------- |
| 1     | quaternion param q1, w (1 in null-rotation) |
| 2     | quaternion param q2, x (0 in null-rotation) |
| 3     | quaternion param q3, y (0 in null-rotation) |
| 4     | quaternion param q4, z (0 in null-rotation) |
| 5     | -                                           |
| 6     | -                                           |
| 7     | -                                           |

##### VEHICLE_CMD_DO_GUIDED_MASTER (221)
- set id of master controller

| param | description  | values                   |
| ----- | ------------ | ------------------------ |
| 1     | system ID    | min: 0, max: 255, inc: 1 |
| 2     | component ID | min: 0, max: 255, inc: 1 |
| 3     | -            |                          |
| 4     | -            |                          |
| 5     | -            |                          |
| 6     | -            |                          |
| 7     | -            |                          |

##### VEHICLE_CMD_DO_GUIDED_LIMITS (222)
- set limits for external control

| param              | description                                                                                                                                                                                                                                   | values | units |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | ----- |
| 1(timeout)         | timeout - maximum time (in seconds) that external controller will be allowed to control vehicle. 0 means no timeout                                                                                                                           |        |       |
| 2(min altitude)    | absolute altitude min (in meters, AMSL) - if vehicle moves below this alt, the command will be aborted and the mission will continue. 0 means no lower altitude limit                                                                         |        |       |
| 3(max altitude)    | absolute altitude max (in meters)- if vehicle moves above this alt, the command will be aborted and the mission will continue. 0 means no upper altitude limit                                                                                |        |       |
| 4(horiz mov limit) | horizontal move limit (in meters, AMSL) - if vehicle moves more than this distance from it's location at the moment the command was executed, the command will be aborted and the mission will continue. 0 means no horizontal altitude limit |        |       |
| 5                  | -                                                                                                                                                                                                                                             |        |       |
| 6                  | -                                                                                                                                                                                                                                             |        |       |
| 7                  | -                                                                                                                                                                                                                                             |        |       |

##### <span style="color:green">VEHICLE_CMD_PREFLIGHT_CALIBRATION (241)</spen>
- Trigger calibration. 
- This command will be only accepted if in pre-flight mode. 
- Except for Temperature Calibration, only one sensor should be set in a single message and all others should be zero.
- 켈리브레이션 명령어, 한번 써보는 것도 나쁘지 않을수도??

| param                  | description                                                                                                                             |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 1(gyro temp)           | 1: gyro calibration, 3: gyro temperature calibration                                                                                    |
| 2(magnetometer)        | 1: magnetometer calibration                                                                                                             |
| 3(ground pressure)     | 1: ground pressure calibration                                                                                                          |
| 4(remote control)      | 1: radio RC calibration, 2: RC trim calibration                                                                                         |
| 5(accelerometer)       | 1: accelerometer calibration, 2: board level calibration, 3: accelerometer temperature calibration, 4: simple accelerometer calibration |
| 6(compmot or airspeed) | 1: APM: compass/motor interference calibration (PX4: airspeed calibration, deprecated), 2: airspeed calibration                         |
| 7(esc or baro)         | 1: ESC calibration, 3: barometer temperature calibration                                                                                |

##### PREFLIGHT_CALIBRATION_TEMPERATURE_CALIBRATION (3)
- param value for VEHICLE_CMD_PREFLIGHT_CALIBRATION to start temperature calibration
- param 설명 없음. MAVLink 문서에도 없음. 아마 그냥 쓰는 명령어인듯?

##### <span style = "color:green">VEHICLE_CMD_PREFLIGHT_REBOOT_SHUTDOWN (246)</span>
- Request the reboot or shutdown of system components.
- 리부트 시키거나 off시키는 명령어

| param        | description                                                                                   |
| ------------ | --------------------------------------------------------------------------------------------- |
| 1(autopilot) | 0: Do nothing for autopilot, 1: Reboot autopilot, 2: Shutdown autopilot.                      |
| 2(companion) | 0: Do nothing for onboard computer, 1: Reboot onboard computer, 2: Shutdown onboard computer. |
| 3            | reserved                                                                                      |
| 4            | reserved                                                                                      |
| 5            | -                                                                                             |
| 6            | -                                                                                             |
| 7            | -                                                                                             |

##### VEHICLE_CMD_GIMBAL_DEVICE_INFORMATION (283)
- Command to ask information about a low level gimbal
- param 값이 제시되지 않음. 그냥 쓰는 명령어인듯?

##### VEHICLE_CMD_MISSION_START (300)
- start running mission

| param         | description                                                                        |
| ------------- | ---------------------------------------------------------------------------------- |
| 1(first item) | first_item: the first mission item to run                                          |
| 2(last item)  | last_item: the last mission item to run (after this item is run, the mission ends) |

##### VEHICLE_CMD_ACTUATOR_TEST (310)
- Actuator testing command

| param | description                                                                                                                                                                                                                                                                   | units                                                                                           |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 1     | Output value: 1 means maximum positive output, 0 to center servos or minimum motor thrust (expected to spin), -1 for maximum negative (if not supported by the motors, i.e. motor is not reversible, smaller than 0 maps to NaN). And NaN maps to disarmed (stop the motors). |                                                                                                 |
| 2     | Timeout after which the test command expires and the output is restored to the previous value. A timeout has to be set for safety reasons. A timeout of 0 means to restore the previous value immediately.                                                                    |                                                                                                 |
| 3     | -                                                                                                                                                                                                                                                                             |                                                                                                 |
| 4     | -                                                                                                                                                                                                                                                                             |                                                                                                 |
| 5     | Actuator Output function                                                                                                                                                                                                                                                      | [ACTUATOR_OUTPUT_FUNCTION](https://mavlink.io/en/messages/common.html#ACTUATOR_OUTPUT_FUNCTION) |
| 6     | -                                                                                                                                                                                                                                                                             |                                                                                                 |
| 7     | -                                                                                                                                                                                                                                                                             |                                                                                                 |

##### VEHICLE_CMD_COMPONENT_ARM_DISARM (400)
- arm/disarm a component

| param  | description           |
| ------ | --------------------- |
| 1(arm) | 1 to arm, 0 to disarm |

##### VEHICLE_CMD_INJECT_FAILURE (420)
- Inject artificial failure for testing purposes
- param 값 없음. MAVLink 기반으로 작성.

| param | description                                     | value                               |
| ----- | ----------------------------------------------- | ----------------------------------- |
| 1     | The unit which is affected by the failure.      | vehicle command에서 FAILURE_UNIT_ 볼 것 |
| 2     | The type how the failure manifests itself.      | vehicle command에서 FAILURE_TYPE_ 볼 것 |
| 3     | Instance affected by failure (0 to signal all). |                                     |

##### VEHICLE_CMD_SET_CAMERA_MODE (530)
- Set camera capture mode (photo, video, etc.)
- param 값 존재하지 않음. MAVLink 기반으로 작성.

| param | description                                                                                                                                                                                                                                                                                                    | values                                                                |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| 1     | Target camera ID. 7 to 255: MAVLink camera component id. 1 to 6 for cameras attached to the autopilot, which don't have a distinct component id. 0: all cameras. This is used to target specific autopilot-connected cameras. It is also used to target specific cameras when the MAV_CMD is used in a mission |                                                                       |
| 2     | camera mode                                                                                                                                                                                                                                                                                                    | [CAMERA_MODE](https://mavlink.io/en/messages/common.html#CAMERA_MODE) |
| 3     | -                                                                                                                                                                                                                                                                                                              |                                                                       |
| 4     | -                                                                                                                                                                                                                                                                                                              |                                                                       |
| 7     | -                                                                                                                                                                                                                                                                                                              |                                                                       |

##### VEHICLE_CMD_DO_GIMBAL_MANAGER_PITCHYAW (1000)
- Setpoint to be sent to a gimbal manager to set a gimbal pitch and yaw
- 짐벌 자체의 pitch와 yaw값을 조정하는 것 같음.
- param 값 code에 없음. MAVLink기반으로 작성.

| param | description                                                                                                                                                                                                                                                | values                                                                                  | units |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ----- |
| 1     | Pitch angle (positive to pitch up, relative to vehicle for FOLLOW mode, relative to world horizon for LOCK mode)                                                                                                                                           | min: -180 max: 180                                                                      | deg   |
| 2     | Yaw angle (positive to yaw to the right, relative to vehicle for FOLLOW mode, absolute to North for LOCK mode).                                                                                                                                            | min: -180 max: 180                                                                      | deg   |
| 3     | Pitch rate (positive to pitch up)                                                                                                                                                                                                                          |                                                                                         | deg/s |
| 4     | Yaw rate (positive to yaw to the right)                                                                                                                                                                                                                    |                                                                                         | deg/s |
| 5     | Yaw rate (positive to yaw to the right)Gimbal manager flags to useComponent ID of gimbal device to address (or 1-6 for non-MAVLink gimbal), 0 for all gimbal device components. Send command multiple times for more than one gimbal (but not all gimbals) | [GIMBAL_MANAGER_FLAGS](https://mavlink.io/en/messages/common.html#GIMBAL_MANAGER_FLAGS) |       |
| 7     |                                                                                                                                                                                                                                                            |                                                                                         |       |

##### VEHICLE_CMD_VIDEO_START_CAPTURE (2500)
- Start a video capture.
- code에 param 존재하지 않음. MAVLink기반으로 작성.

| param | description                                                                                                                                                                                                                                                                                                    | units                  |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| 1     | Video Stream ID (0 for all streams)                                                                                                                                                                                                                                                                            |                        |
| 2     | Frequency CAMERA_CAPTURE_STATUS messages should be sent while recording (0 for no messages, otherwise frequency)                                                                                                                                                                                               | Hz                     |
| 3     | Target camera ID. 7 to 255: MAVLink camera component id. 1 to 6 for cameras attached to the autopilot, which don't have a distinct component id. 0: all cameras. This is used to target specific autopilot-connected cameras. It is also used to target specific cameras when the MAV_CMD is used in a mission | min: 0 max: 255 inc: 1 |
| 4     | -                                                                                                                                                                                                                                                                                                              |                        |
| 5     | -                                                                                                                                                                                                                                                                                                              |                        |
| 6     | -                                                                                                                                                                                                                                                                                                              |                        |
| 7     | -                                                                                                                                                                                                                                                                                                              |                        |

##### VEHICLE_CMD_VIDEO_STOP_CAPTURE(2501)
- stop the current video capture
- code에 param 존재하지 않음. MAVLink 기반으로 작성.

| param | description                                                                                                                                                                                                                                                                                                     | values                 |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| 1     | Video Stream ID (0 for all streams)                                                                                                                                                                                                                                                                             | min: 0 inc: 1          |
| 2     | Target camera ID. 7 to 255: MAVLink camera component id. 1 to 6 for cameras attached to the autopilot, which don't have a distinct component id. 0: all cameras. This is used to target specific autopilot-connected cameras. It is also used to target specific cameras when the MAV_CMD is used in a mission. | min: 0 max: 255 inc: 1 |
| 3     | -                                                                                                                                                                                                                                                                                                               |                        |
| 4     | -                                                                                                                                                                                                                                                                                                               |                        |
| 5     | -                                                                                                                                                                                                                                                                                                               |                        |
| 6     | -                                                                                                                                                                                                                                                                                                               |                        |
| 7     | -                                                                                                                                                                                                                                                                                                               |                        |

##### VEHICLE_CMD_DO_VTOL_TRANSITION (3000)
- Request VTOL transition
- code에 param 존재하지 않음. MAVLink 기반으로 작성.
- vtol에 일반적이지 않은 transition에 한해서 사용 가능한 명령어인거 같음.
- 일반적인 transition은 MAV_VTOL_STATE_MC, MAV_VTOL_STATE_FW 사용하라고 권장함.
- 급격한 transition, 혹은 transition 강제하는 기능이 들어간 명령어인거 같음.

| param | description                                                                                                                                                                                                                                                          | values                                                                      |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| 1     | The target VTOL state. For normal transitions, only MAV_VTOL_STATE_MC and MAV_VTOL_STATE_FW can be used                                                                                                                                                              | [MAV_VTOL_STATE](https://mavlink.io/en/messages/common.html#MAV_VTOL_STATE) |
| 2     | Force immediate transition to the specified MAV_VTOL_STATE. 1: Force immediate, 0: normal transition. Can be used, for example, to trigger an emergency "Quadchute". Caution: Can be dangerous/damage vehicle, depending on autopilot implementation of this command |                                                                             |

