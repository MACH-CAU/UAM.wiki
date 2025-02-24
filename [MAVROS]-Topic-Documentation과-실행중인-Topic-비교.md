# Sup

* ### `mavros_node` : main communication node.

1. `mavlink/from` (mavros_msgs/Mavlink)
    Mavlink stream from autopilot.
2. `diagnostics` (diagnostic_msgs/DiagnosticStatus)
    Diagnostic status information.

* ### `gcs_bridge` : Additional proxy. Old name ros_udp.

1. `mavlink/to` (mavros_msgs/Mavlink)

    Mavlink stream to autopilot.

* ### `3dr_radio` : Publish 3DR Radio status to diagnostics and topic.
1. `/mavros/radio_status` (mavros_msgs/RadioStatus)

    Status received from modem, same as RADIO_STATUS message.

* ### `hil_controls` : Publish HIL_CONTROLS New in 0.18
1. `/mavros/hil_controls/hil_controls` (mavros_msgs/HilControls)

    HIL data

* ### `global_position` : Publish global position information fused by FCU and raw GPS data.
1. `/mavros/global_position/global` (sensor_msgs/NavSatFix)

    GPS Fix. IMPORTANT: Altitude is specified as ellipsoid height and care must be taken to avoid a common pitfall. See this section for more.

2. `/mavros/global_position/local` (geometry_msgs/PoseWithCovarianceStamped)

    UTM coords.
3. `/mavros/global_position/gp_vel` (geometry_msgs/TwistStamped)

    Velocity fused by FCU.
4. `/mavros/global_position/rel_alt` (std_msgs/Float64)

    Relative altitude.
5. `/mavros/global_position/compass_hdg` (std_msgs/Float64)

    Compass heading in degrees.
6. `/mavros/global_position/raw/fix` (sensor_msgs/NavSatFix)

    GPS position fix reported by the device.
7. `/mavros/global_position/raw/gps_vel` (geometry_msgs/TwistStamped)

    Velocity output from the GPS device.

* ### `imu_pub` : Publish IMU state
1. `/mavros/imu/data` (sensor_msgs/Imu)
    
    Imu data, orientation computed by FCU
2. `/mavros/imu/data_raw` (sensor_msgs/Imu)
    
    Raw IMU data without orientation
3. `/mavros/imu/mag` (sensor_msgs/MagneticField)
    
    FCU compass data
4. `/mavros/imu/temperature` (sensor_msgs/Temperature)
    
    Temperature reported by FCU (usually from barometer)
5. `/mavros/imu/atm_pressure` (sensor_msgs/FluidPressure)
    
    Air pressure.

* ### `local_position` :  Publish LOCAL_POSITION_NED in TF and PoseStamped topic.

1. `/mavros/local_position/pose` (geometry_msgs/PoseStamped)

    Local position from FCU.
2. `/mavros/local_position/velocity` (geometry_msgs/TwistStamped)

    Velocity data from FCU.

* ### `manual_control` : Publish MANUAL_CONTROL message (user input).

1. `/mavros/manual_control/control` (mavros_msgs/ManualControl)

    RC Rx, interpreted and normalized.

* ### `rc_io` : Publish RC receiver inputs.

1. `/mavros/rc/in` (mavros_msgs/RCIn)

    Publish RC inputs` (in raw milliseconds)
2. `/mavros/rc/out` (mavros_msgs/RCOut)

    Publish FCU servo outputs

* ### `/mavros/setpoint_raw` : Send RAW setpoint messages to FCU and provide loopback topics (PX4).

1. `/mavros/setpoint_raw/target_local`  (mavros_msgs/PositionTarget)

   Local target loopback.

2. `/mavros/setpoint_raw/target_global` (mavros_msgs/GlobalPositionTarget)

   Global target loopback.
3. `/mavros/setpoint_raw/target_attitude` (mavros_msgs/AttitudeTarget)
  
   Attitude target loopback.

* ### `sys_status` : System status plugin. Handles FCU detection. REQUIRED never blacklist it!.
1. `/movros/state` (mavros_msgs/State)

    FCU state
2. `/movros/battery` (mavros_msgs/BatteryStatus)
   
    FCU battery status report. DEPRECATED
3. `/movros/battery` (sensor_msgs/BatteryState)
    
    FCU battery status report. New in Kinetic
4. `/movros/extended_state` (mavros_msgs/ExtendedState)
    
    Landing detector and VTOL state.

* ### `sys_time` : System time plugin. Does time syncronization on PX4.

1. `/mavros/time_reference` (sensor_msgs/TimeReference)
    
    Time reference computed from SYSTEM_TIME.

* ### `vfr_hud` : Publish VFR_HUD and WIND messages.
1. `/mavros/vfr_hud` (mavros_msgs/VFR_HUD)
    
    Data for HUD.
2. `/mavros/wind_estimation` (geometry_msgs/TwistStamped)
    
    Wind estimation from FCU (APM).

* ### `waypoint` : Allows to access to FCU mission (waypoints).
1. `/mavros/mission/reached` (mavros_msgs/WaypointReached)
    
    Publishes on reaching a waypoint from MISSION_ITEM_REACHED message.
2. `/mavros/mission/waypoints` (mavros_msgs/WaypointList)
    
    Current waypoint table. Updates on changes.

 

# Pub
* ### `mavros_node` : main communication node.

1. `mavlink/from` (mavros_msgs/Mavlink)
    
    Mavlink stream from autopilot.
2. `diagnostics` (diagnostic_msgs/DiagnosticStatus)

    Diagnostic status information.


* ### `gcs_bridge` : Additional proxy. Old name ros_udp.
1. `mavlink/to (mavros_msgs/Mavlink`)
    
    Mavlink stream to autopilot.

* ### `event_launcher` : Listens to arming status, triggers and run programs on event. Example config.

1. `mavros/state` (mavros_msgs/State)
    
    Source of arming events.


* ### `actuator_control` : Sends acruator commands to FCU.
1. `/mavros/actuator_control` (mavros_msgs/ActuatorControl)
    
    actuator command

* ### `manual_control` : Publish MANUAL_CONTROL message (user input).

2. `/mavros/manual_control/send` (mavros_msgs/ManualControl)
    
    RC Rx, interpreted and normalized.

* ### `rc_io` : Publish RC receiver inputs.

1. `/mavros/rc/override` (mavros_msgs/OverrideRCIn)
    
    Send RC override message to FCU. APM and PX4 only. APM requires setup FCU param SYSID_MYGCS to match mavros system id.
    Not recommended to use in automatic control because lack of safety mechanisms. 
    Use one of setpoint plugins and OFFBOARD mode.


* ### `safety_area` : Sends safety allowed area to FCU. Initial area can be loaded from parameters.

1. `/mavros/safety_area/set` (geometry_msgs/PolygonStamped)

    Volumetric area described by two corners.

* ### `setpoint_accel` : Send acceleration setpoint.

1. `/mavros/setpoint_accel/accel` (geometry_msgs/Vector3Stamped)
    
    Acceleration or force setpoint vector.

* ### `setpoint_attitude` : Send attitude setpoint using SET_ATTITUDE_TARGET.

1. `/mavros/setpoint_attitude/cmd_vel` (geometry_msgs/TwistStamped)

    Send angular velocity.
2. `/mavros/setpoint_attitude/attitude` (geometry_msgs/PoseStamped)

    Send attitude setpoint.
3. `/mavros/setpoint_attitude/thrust` (mavros_msgs/Thrust)

    Send throttle value(0/~/1)

* ### `setpoint_position` : Sends position setpoint using SET_POSITION_TARGET_GLOBAL_INT or SET_POSITION_TARGET_LOCAL_NED.

1. `/mavros/setpoint_position/global` (geographic_msgs/GeoPoseStamped)

    Global frame setpoint position. Sends an LLA to the flight controller. Only YAW axis extracted from orientation field. IMPORTANT: Altitude is interpreted as AMSL and care must be taken to avoid a common pitfall. See this section for more.

2. `/mavros/setpoint_position/local` (geometry_msgs/PoseStamped)

    Local frame setpoint position. Only YAW axis extracted from orientation field.

3. `/mavros/setpoint_position/global_to_local` (geographic_msgs/GeoPoseStamped)

    The old implementation of `/mavros/setpoint_position/global. Converts LLA to local ENU. This was done as a workaround before the flight controller could accept LLA setpoints directly. Consider using `/mavros/setpoint_position/global instead. See the details here. Only YAW axis extracted from orientation field.

* ### `/mavros/setpoint_raw` : Send RAW setpoint messages to FCU and provide loopback topics (PX4).

1. `/mavros/setpoint_raw/local` (mavros_msgs/PositionTarget)

	Lcal position, velocity and acceleration setpoint.
2. `/mavros/setpoint_raw/global` (mavros_msgs/GlobalPositionTarget)

	Global position, velocity and acceleration setpoint.
3. `/mavros/setpoint_raw/attitude` (mavros_msgs/AttitudeTarget)

	Attitude, angular rate and thrust setpoint.

* ### `setpoint_velocity` : Send velocity setpoint to FCU.

1. `/mavros/setpoint_velocity/cmd_vel_unstamped` (geometry_msgs/Twist)
    
    Velocity setpoint

### 참고문헌 : https://wiki.ros.org/mavros#Subscribed_Topics

## 실제 Topic과 비교


| **Published topics**                          | Data type                                    |     |
| --------------------------------------------- | -------------------------------------------- | :-: |
| /diagnostics                                  | diagnostic_msgs/msg/DiagnosticArray          |  X  |
| /mavros/adsb/vehicle                          | mavros_msgs/msg/ADSBVehicle                  |  X  |
| /mavros/altitude                              | mavros_msgs/msg/Altitude                     |  X  |
| /mavros/battery                               | sensor_msgs/msg/BatteryState                 |  O  |
| /mavros/cam_imu_sync/cam_imu_stamp            | mavros_msgs/msg/CamIMUStamp                  |  X  |
| /mavros/camera/image_captured                 | mavros_msgs/msg/CameraImageCaptured          |  X  |
| /mavros/debug_value/debug                     | mavros_msgs/msg/DebugValue                   |  X  |
| /mavros/debug_value/debug_float_array         | mavros_msgs/msg/DebugValue                   |  X  |
| /mavros/debug_value/debug_vector              | mavros_msgs/msg/DebugValue                   |  X  |
| /mavros/debug_value/named_value_float         | mavros_msgs/msg/DebugValue                   |  X  |
| /mavros/debug_value/named_value_int           | mavros_msgs/msg/DebugValue                   |  X  |
| /mavros/esc_status/info                       | mavros_msgs/msg/ESCInfo                      |  X  |
| /mavros/esc_status/status                     | mavros_msgs/msg/ESCStatus                    |  X  |
| /mavros/esc_telemetry/telemetry               | mavros_msgs/msg/ESCTelemetry                 |  X  |
| /mavros/estimator_status                      | mavros_msgs/msg/EstimatorStatus              |  X  |
| /mavros/extended_state                        | mavros_msgs/msg/ExtendedState                |  O  |
| /mavros/geofence/fences                       | mavros_msgs/msg/WaypointList                 |  X  |
| /mavros/gimbal_control/device/attitude_status | mavros_msgs/msg/GimbalDeviceAttitudeStatus   |  X  |
| /mavros/gimbal_control/device/info            | mavros_msgs/msg/GimbalDeviceInformation      |  X  |
| /mavros/gimbal_control/manager/info           | mavros_msgs/msg/GimbalManagerInformation     |  X  |
| /mavros/gimbal_control/manager/status         | mavros_msgs/msg/GimbalManagerStatus          |  X  |
| /mavros/global_position/compass_hdg           | std_msgs/msg/Float64                         |  O  |
| /mavros/global_position/global                | sensor_msgs/msg/NavSatFix                    |  O  |
| /mavros/global_position/gp_lp_offset          | geometry_msgs/msg/PoseStamped                |  X  |
| /mavros/global_position/gp_origin             | geographic_msgs/msg/GeoPointStamped          |  X  |
| /mavros/global_position/local                 | nav_msgs/msg/Odometry                        |  O  |
| /mavros/global_position/raw/fix               | sensor_msgs/msg/NavSatFix                    |  O  |
| /mavros/global_position/raw/gps_vel           | geometry_msgs/msg/TwistStamped               |  O  |
| /mavros/global_position/raw/satellites        | std_msgs/msg/UInt32                          |  X  |
| /mavros/global_position/rel_alt               | std_msgs/msg/Float64                         |  O  |
| /mavros/gps_rtk/rtk_baseline                  | mavros_msgs/msg/RTKBaseline                  |  X  |
| /mavros/gpsstatus/gps1/raw                    | mavros_msgs/msg/GPSRAW                       |  X  |
| /mavros/gpsstatus/gps1/rtk                    | mavros_msgs/msg/GPSRTK                       |  X  |
| /mavros/gpsstatus/gps2/raw                    | mavros_msgs/msg/GPSRAW                       |  X  |
| /mavros/gpsstatus/gps2/rtk                    | mavros_msgs/msg/GPSRTK                       |  X  |
| /mavros/hil/actuator_controls                 | mavros_msgs/msg/HilActuatorControls          |  X  |
| /mavros/hil/controls                          | mavros_msgs/msg/HilControls                  |  O  |
| /mavros/home_position/home                    | mavros_msgs/msg/HomePosition                 |  X  |
| /mavros/imu/data                              | sensor_msgs/msg/Imu                          |  O  |
| /mavros/imu/data_raw                          | sensor_msgs/msg/Imu                          |  O  |
| /mavros/imu/diff_pressure                     | sensor_msgs/msg/FluidPressure                |  X  |
| /mavros/imu/mag                               | sensor_msgs/msg/MagneticField                |  X  |
| /mavros/imu/static_pressure                   | sensor_msgs/msg/FluidPressure                |  X  |
| /mavros/imu/temperature_baro                  | sensor_msgs/msg/Temperature                  |  X  |
| /mavros/imu/temperature_imu                   | sensor_msgs/msg/Temperature                  |  X  |
| /mavros/landing_target/lt_marker              | geometry_msgs/msg/Vector3Stamped             |  X  |
| /mavros/landing_target/pose_in                | geometry_msgs/msg/PoseStamped                |  X  |
| /mavros/local_position/accel                  | geometry_msgs/msg/AccelWithCovarianceStamped |  X  |
| /mavros/local_position/odom                   | nav_msgs/msg/Odometry                        |  X  |
| /mavros/local_position/pose                   | geometry_msgs/msg/PoseStamped                |  O  |
| /mavros/local_position/pose_cov               | geometry_msgs/msg/PoseWithCovarianceStamped  |  X  |
| /mavros/local_position/velocity_body          | geometry_msgs/msg/TwistStamped               |  X  |
| /mavros/local_position/velocity_body_cov      | geometry_msgs/msg/TwistWithCovarianceStamped |  X  |
| /mavros/local_position/velocity_local         | geometry_msgs/msg/TwistStamped               |  X  |
| /mavros/log_transfer/raw/log_data             | mavros_msgs/msg/LogData                      |  X  |
| /mavros/log_transfer/raw/log_entry            | mavros_msgs/msg/LogEntry                     |  X  |
| /mavros/mag_calibration/report                | mavros_msgs/msg/MagnetometerReporter         |  X  |
| /mavros/mag_calibration/status                | std_msgs/msg/UInt8                           |  X  |
| /mavros/manual_control/control                | mavros_msgs/msg/ManualControl                |  O  |
| /mavros/mission/reached                       | mavros_msgs/msg/WaypointReached              |  O  |
| /mavros/mission/waypoints                     | mavros_msgs/msg/WaypointList                 |  O  |
| /mavros/mount_control/orientation             | geometry_msgs/msg/Quaternion                 |  X  |
| /mavros/mount_control/status                  | geometry_msgs/msg/Vector3Stamped             |  X  |
| /mavros/nav_controller_output/output          | mavros_msgs/msg/NavControllerOutput          |  X  |
| /mavros/odometry/in                           | nav_msgs/msg/Odometry                        |  X  |
| /mavros/optical_flow/ground_distance          | sensor_msgs/msg/Range                        |  X  |
| /mavros/optical_flow/raw/optical_flow         | mavros_msgs/msg/OpticalFlow                  |  X  |
| /mavros/param/event                           | mavros_msgs/msg/ParamEvent                   |  X  |
| /mavros/px4flow/ground_distance               | sensor_msgs/msg/Range                        |  X  |
| /mavros/px4flow/raw/optical_flow_rad          | mavros_msgs/msg/OpticalFlowRad               |  X  |
| /mavros/px4flow/temperature                   | sensor_msgs/msg/Temperature                  |  X  |
| /mavros/radio_status                          | mavros_msgs/msg/RadioStatus                  |  O  |
| /mavros/rallypoint/rallypoints                | mavros_msgs/msg/WaypointList                 |  X  |
| /mavros/rc/in                                 | mavros_msgs/msg/RCIn                         |  O  |
| /mavros/rc/out                                | mavros_msgs/msg/RCOut                        |  O  |
| /mavros/setpoint_raw/target_attitude          | mavros_msgs/msg/AttitudeTarget               |  O  |
| /mavros/setpoint_raw/target_global            | mavros_msgs/msg/GlobalPositionTarget         |  O  |
| /mavros/setpoint_raw/target_local             | mavros_msgs/msg/PositionTarget               |  O  |
| /mavros/setpoint_trajectory/desired           | nav_msgs/msg/Path                            |  X  |
| /mavros/state                                 | mavros_msgs/msg/State                        |  O  |
| /mavros/status_event                          | mavros_msgs/msg/StatusEvent                  |  X  |
| /mavros/statustext/recv                       | mavros_msgs/msg/StatusText                   |  X  |
| /mavros/sys_status                            | mavros_msgs/msg/SysStatus                    |  X  |
| /mavros/target_actuator_control               | mavros_msgs/msg/ActuatorControl              |  X  |
| /mavros/terrain/report                        | mavros_msgs/msg/TerrainReport                |  X  |
| /mavros/time_reference                        | sensor_msgs/msg/TimeReference                |  O  |
| /mavros/timesync_status                       | mavros_msgs/msg/TimesyncStatus               |  X  |
| /mavros/trajectory/desired                    | mavros_msgs/msg/Trajectory                   |  X  |
| /mavros/tunnel/out                            | mavros_msgs/msg/Tunnel                       |  X  |
| /mavros/vfr_hud                               | mavros_msgs/msg/VfrHud                       |  O  |
| /mavros/wind_estimation                       | geometry_msgs/msg/TwistWithCovarianceStamped |  O  |
| /move_base_simple/goal                        | geometry_msgs/msg/PoseStamped                |  X  |
| /parameter_events                             | rcl_interfaces/msg/ParameterEvent            |  X  |
| /rosout                                       | rcl_interfaces/msg/Log                       |  X  |
| /tf                                           | tf2_msgs/msg/TFMessage                       |  X  |
| /tf_static                                    | tf2_msgs/msg/TFMessage                       |  X  |
| /uas1/mavlink_sink                            | mavros_msgs/msg/Mavlink                      |  X  |
| /uas1/mavlink_source                          | mavros_msgs/msg/Mavlink                      |  X  |

| **Subscribed topics**                             | Data type                                    |     |
| ------------------------------------------------- | -------------------------------------------- | :-: |
| /mavros/actuator_control                          | mavros_msgs/msg/ActuatorControl              |  O  |
| /mavros/adsb/send                                 | mavros_msgs/msg/ADSBVehicle                  |  X  |
| /mavros/cellular_status/status                    | mavros_msgs/msg/CellularStatus               |  X  |
| /mavros/companion_process/status                  | mavros_msgs/msg/CompanionProcessStatus       |  X  |
| /mavros/debug_value/send                          | mavros_msgs/msg/DebugValue                   |  X  |
| /mavros/fake_gps/mocap/tf                         | geometry_msgs/msg/TransformStamped           |  X  |
| /mavros/gimbal_control/device/set_attitude        | mavros_msgs/msg/GimbalDeviceSetAttitude      |  X  |
| /mavros/gimbal_control/manager/set_attitude       | mavros_msgs/msg/GimbalManagerSetAttitude     |  X  |
| /mavros/gimbal_control/manager/set_manual_control | mavros_msgs/msg/GimbalManagerSetPitchyaw     |  X  |
| /mavros/gimbal_control/manager/set_pitchyaw       | mavros_msgs/msg/GimbalManagerSetPitchyaw     |  X  |
| /mavros/global_position/global                    | sensor_msgs/msg/NavSatFix                    |  O  |
| /mavros/global_position/gp_origin                 | geographic_msgs/msg/GeoPointStamped          |  X  |
| /mavros/global_position/set_gp_origin             | geographic_msgs/msg/GeoPointStamped          |  X  |
| /mavros/gps_input/gps_input                       | mavros_msgs/msg/GPSINPUT                     |  X  |
| /mavros/gps_rtk/send_rtcm                         | mavros_msgs/msg/RTCM                         |  X  |
| /mavros/hil/gps                                   | mavros_msgs/msg/HilGPS                       |  X  |
| /mavros/hil/imu_ned                               | mavros_msgs/msg/HilSensor                    |  X  |
| /mavros/hil/optical_flow                          | mavros_msgs/msg/OpticalFlowRad               |  X  |
| /mavros/hil/rc_inputs                             | mavros_msgs/msg/RCIn                         |  X  |
| /mavros/hil/state                                 | mavros_msgs/msg/HilStateQuaternion           |  X  |
| /mavros/home_position/home                        | mavros_msgs/msg/HomePosition                 |  X  |
| /mavros/home_position/set                         | mavros_msgs/msg/HomePosition                 |  X  |
| /mavros/landing_target/pose                       | geometry_msgs/msg/PoseStamped                |  X  |
| /mavros/local_position/pose                       | geometry_msgs/msg/PoseStamped                |  O  |
| /mavros/manual_control/send                       | mavros_msgs/msg/ManualControl                |  O  |
| /mavros/mission/waypoints                         | mavros_msgs/msg/WaypointList                 |  O  |
| /mavros/mocap/pose                                | geometry_msgs/msg/PoseStamped                |  X  |
| /mavros/mocap/tf                                  | geometry_msgs/msg/TransformStamped           |  X  |
| /mavros/mount_control/command                     | mavros_msgs/msg/MountControl                 |  X  |
| /mavros/obstacle/send                             | sensor_msgs/msg/LaserScan                    |  X  |
| /mavros/odometry/out                              | nav_msgs/msg/Odometry                        |  X  |
| /mavros/onboard_computer/status                   | mavros_msgs/msg/OnboardComputerStatus        |  X  |
| /mavros/optical_flow/raw/send                     | mavros_msgs/msg/OpticalFlow                  |  X  |
| /mavros/play_tune                                 | mavros_msgs/msg/PlayTuneV2                   |  X  |
| /mavros/px4flow/raw/send                          | mavros_msgs/msg/OpticalFlowRad               |  X  |
| /mavros/rc/override                               | mavros_msgs/msg/OverrideRCIn                 |  O  |
| /mavros/setpoint_accel/accel                      | geometry_msgs/msg/Vector3Stamped             |  O  |
| /mavros/setpoint_attitude/cmd_vel                 | geometry_msgs/msg/TwistStamped               |  O  |
| /mavros/setpoint_attitude/thrust                  | mavros_msgs/msg/Thrust                       |  O  |
| /mavros/setpoint_position/global                  | geographic_msgs/msg/GeoPoseStamped           |  O  |
| /mavros/setpoint_position/global_to_local         | geographic_msgs/msg/GeoPoseStamped           |  O  |
| /mavros/setpoint_position/local                   | geometry_msgs/msg/PoseStamped                |  O  |
| /mavros/setpoint_raw/attitude                     | mavros_msgs/msg/AttitudeTarget               |  O  |
| /mavros/setpoint_raw/global                       | mavros_msgs/msg/GlobalPositionTarget         |  O  |
| /mavros/setpoint_raw/local                        | mavros_msgs/msg/PositionTarget               |  O  |
| /mavros/setpoint_trajectory/local                 | trajectory_msgs/msg/MultiDOFJointTrajectory  |  X  |
| /mavros/setpoint_velocity/cmd_vel                 | geometry_msgs/msg/TwistStamped               |  X  |
| /mavros/setpoint_velocity/cmd_vel_unstamped       | geometry_msgs/msg/Twist                      |  O  |
| /mavros/statustext/send                           | mavros_msgs/msg/StatusText                   |  X  |
| /mavros/trajectory/generated                      | mavros_msgs/msg/Trajectory                   |  X  |
| /mavros/trajectory/path                           | nav_msgs/msg/Path                            |  X  |
| /mavros/tunnel/in                                 | mavros_msgs/msg/Tunnel                       |  X  |
| /mavros/vision_pose/pose                          | geometry_msgs/msg/PoseStamped                |  X  |
| /mavros/vision_pose/pose_cov                      | geometry_msgs/msg/PoseWithCovarianceStamped  |  X  |
| /mavros/vision_speed/speed_twist                  | geometry_msgs/msg/TwistStamped               |  X  |
| /mavros/vision_speed/speed_twist_cov              | geometry_msgs/msg/TwistWithCovarianceStamped |  X  |
| /mavros/vision_speed/speed_vector                 | geometry_msgs/msg/Vector3Stamped             |  X  |
| /parameter_events                                 | rcl_interfaces/msg/ParameterEvent            |  X  |
| /tf                                               | tf2_msgs/msg/TFMessage                       |  X  |
| /tf_static                                        | tf2_msgs/msg/TFMessage                       |  X  |
| /uas1/mavlink_sink                                | mavros_msgs/msg/Mavlink                      |  X  |
| /uas1/mavlink_source                              | mavros_msgs/msg/Mavlink                      |  X  |
