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
