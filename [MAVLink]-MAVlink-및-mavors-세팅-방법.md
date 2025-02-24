(Updated : 2024.03.14 - by. Giromi)

mavlink와 mavros가 모두 설치한 후 confinguration 하는 법 입니다.


## mavros ↔ gazebo Sim

### mavros launch 세팅
mavros가 깔려있는 디렉토리로 이동합니다.
```shell
cd /opt/ros/humble/share/mavros/launch
```



px4.launch파일 편집기로 엽니다.
```shell
# vim 이용자
vim px4.launch

# vscode 이용자
code px4.launch

# 그냥 기본 리눅스 메모장
gedit px4.launch

```


아래와 같이 `fcu_url` 부분을 주석처리하고 default 값에 `udp://:14540@127.0.0.1:14557`을 적어줍니다.
이유에 대해서 알고자 한다면 아래 링크를 읽어보세요
[ros interface 공부](https://docs.px4.io/main/en/simulation/ros_interface.html)
```xml
<launch>
    <!-- <arg name="fcu_url" default="" /> -->
    <arg name="fcu_url" default="udp://:14540@127.0.0.1:14557" />
  <arg name="gcs_url" default=""/>
    <arg name="tgt_system" default="1" />
    <arg name="tgt_component" default="1" />
    <arg name="log_output" default="screen" />
    <arg name="fcu_protocol" default="v2.0" />
    <arg name="respawn_mavros" default="false" />
    <arg name="namespace" default="mavros"/>
    <include file="$(find-pkg-share mavros)/launch/node.launch">
        <arg name="pluginlists_yaml" value="$(find-pkg-share mavros)/launch/px4_pluginlists.yaml" />
        <arg name="config_yaml" value="$(find-pkg-share mavros)/launch/px4_config.yaml" />
        <arg name="fcu_url" value="$(var fcu_url)" />
        <arg name="gcs_url" value="$(var gcs_url)" />
        <arg name="tgt_system" value="$(var tgt_system)" />
        <arg name="tgt_component" value="$(var tgt_component)" />
        <arg name="log_output" value="$(var log_output)" />
        <arg name="fcu_protocol" value="$(var fcu_protocol)" />
        <arg name="respawn_mavros" value="$(var respawn_mavros)" />
        <arg name="namespace" value="$(var namespace)"/>
    </include>
</launch>
```

mavros launch를 실행합니다.
```shell
ros2 launch mavros px4.launch
```


### gazebo Sim 실행

PX4_Autopilot 디렉토리로 이동합니다.
```shell
cd (여러분이 다운받은 어딘가)/PX4_Autopilot/
```

원하는 기종으로 시뮬레이션을 시작합니다.
```shell
make px4_sitl gz_x500
```

### 연결확인

#### mavros launch logs로 확인하기
`ros2 launch mavros px4.launch`이 명령어를 실행한 터미널의 출력을 보고 연결이 되었는 지 확인합니다.

<img width="613" alt="Pasted image 20240315001016" src="https://github.com/Giromi/VTOL/assets/60354633/42546407-914a-4639-ba88-b2f9055eb4c9">

#### /mavros/state 확인하기
mavros에서 gazebo와 정확히 연결된 것을 확인하고자 한다면 해당 토픽을 echo하면 됩니다.
```shell
ros2 topic echo /mavros/state
```

<img width="527" alt="Pasted image 20240315001343" src="https://github.com/Giromi/VTOL/assets/60354633/6273354c-5d50-4643-9d30-7aef8db5b242">



## mavros ↔ PX4 FC

### mavros launch 세팅
mavros가 깔려있는 디렉토리로 이동합니다.
```shell
cd /opt/ros/humble/share/mavros/launch
```



px4.launch파일 편집기로 엽니다.
```shell
# vim 이용자
vim px4.launch

# vscode 이용자
code px4.launch

# 그냥 기본 리눅스 메모장
gedit px4.launch

```


아래와 같이 `fcu_url` 부분을 주석처리하고 default 값에 `udp://:14540@127.0.0.1:14540`을 적어줍니다.
```xml
<launch>
    <!-- <arg name="fcu_url" default="" /> -->
    <arg name="fcu_url" default="udp://:14540@localhost:14540" />
  <arg name="gcs_url" default=""/>
    <arg name="tgt_system" default="1" />
    <arg name="tgt_component" default="1" />
    <arg name="log_output" default="screen" />
    <arg name="fcu_protocol" default="v2.0" />
    <arg name="respawn_mavros" default="false" />
    <arg name="namespace" default="mavros"/>
    <include file="$(find-pkg-share mavros)/launch/node.launch">
        <arg name="pluginlists_yaml" value="$(find-pkg-share mavros)/launch/px4_pluginlists.yaml" />
        <arg name="config_yaml" value="$(find-pkg-share mavros)/launch/px4_config.yaml" />
        <arg name="fcu_url" value="$(var fcu_url)" />
        <arg name="gcs_url" value="$(var gcs_url)" />
        <arg name="tgt_system" value="$(var tgt_system)" />
        <arg name="tgt_component" value="$(var tgt_component)" />
        <arg name="log_output" value="$(var log_output)" />
        <arg name="fcu_protocol" value="$(var fcu_protocol)" />
        <arg name="respawn_mavros" value="$(var respawn_mavros)" />
        <arg name="namespace" value="$(var namespace)"/>
    </include>
</launch>
```


### Mavlink Router 실행

PX4_Autopilot 디렉토리로 이동합니다.
```shell
cd (여러분이 다운받은 어딘가)/PX4_Autopilot/
```

px4.conf를  편집기로 엽니다.
```shell
# vim 이용자
vim px4.conf

# vscode 이용자
code px4.conf

# 그냥 기본 리눅스 메모장
gedit px4.conf
```

PX4-Autopilot폴더 내에 `px4.conf` 파일을 만들고자 아래의 내용을 복붙합니다.
```conf
[General]
TcpServerPort=0
ReportStats=false
MavlinkDialect=auto

[UartEndpoint FCU]
Device = /dev/ttyUSB0
Baud = 57600

[UdpEndpoint MAVROS]
Mode = Normal
Address = 127.0.0.1
Port = 14540

[UdpEndpoint GCS]
Mode = Normal
Address = 127.0.0.1
Port = 14550
```

`px4.conf`파일이 존재하는 위치에서 아래의 명령어를 실행합니다.
(단, mavros node나 QGC가 켜져있으면 안됩니다.)


```shell
mavlink-routered -c px4.conf
```

mavros launch를 실행합니다.
```shell
ros2 launch mavros px4.launch
```

동일하게 FC와 연결되었는 지 확인합니다.

<img width="613" alt="Pasted image 20240315001016" src="https://github.com/Giromi/VTOL/assets/60354633/42546407-914a-4639-ba88-b2f9055eb4c9">
<img width="527" alt="Pasted image 20240315001343" src="https://github.com/Giromi/VTOL/assets/60354633/6273354c-5d50-4643-9d30-7aef8db5b242">


QGC(QGroundControl)을 실행합니다.
```shell
(이거는 다운받은거 실행하면 됨)
```

두개 동시에 켜져있으면 성공입니다.

