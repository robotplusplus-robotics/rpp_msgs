cmake_minimum_required(VERSION 3.5)
set(CMAKE_CXX_STANDARD 17)

project(rpp_msgs)

find_package(catkin REQUIRED COMPONENTS
  std_msgs
  message_generation
)

# Add message files

add_message_files(
  FILES
  BatteryState.msg
  DeviceState.msg
  ErrorState.msg
  LightState.msg
  MotorState.msg
  SingleMotorState.msg
  SetDevice.msg
  SetErrorMask.msg
  SetLight.msg
)

generate_messages(
  DEPENDENCIES
  std_msgs
)

catkin_package()