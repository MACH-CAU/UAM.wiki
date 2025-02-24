### 참고 링크
- https://discourse.ros.org/t/long-range-ros-2-data-transmission-using-sik-telemetry-radios/32847 참고할 것.

### 준비물
- bind되어있는 telemetry 한 쌍
- 컴퓨터 2대(편의상 com1, com2라고 설명하겠음)
- 적당한 개념

### 방법
1. com1에 SiK telemetry 를 연결한 후 device 찾기
```
ls -l /dev/ttyUSB*
```

2.  com1에 ip 할당하고 연결할 ip 입력해주기 (1번 코드 출력값에 따라 USB숫자가 달라짐. 0이 아니면 코드에서 해당 숫자 수정할 것)(ip 는 10.0.0.1로 할당)
```
sudo pppd -detach nocrtscts lock noauth passive persist holdoff 3 maxfail 0 local 10.0.0.1:10.0.0.2 /dev/ttyUSB0 57600
```

3. com2에 ip 할당하고 연결할 ip 입력해주기(2번과 동일)(ip 는 10.0.0.2로 할당)
```
sudo pppd -detach nocrtscts lock noauth passive persist holdoff 3 maxfail 0 local 10.0.0.2:10.0.0.1 /dev/ttyUSB0 57600
```

4. 다음 명령어를 com1, com2에 각각 입력할 것.
```
ros2 topic pub /talker std_msgs/msg/String "{data: 'Hello world'}"
```

```
ros2 topic echo /talker
```

### Notes
- pppd방식만 사용함
- programming 필요 없음