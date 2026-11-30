# SPDX-License-Identifier: MIT
# Copyright (c) 2026 Johns Hopkins University

cmake_minimum_required(VERSION 3.16)
project(dvrk_config_iros26 VERSION 0.1.0)

find_package(ament_cmake REQUIRED)

install(
  FILES
    MTML-22723.json
    MTMR-22403.json
    PSM1-327598.json
    PSM2-27374.json
    gc-MTML-22723.json
    gc-MTMR-22403.json
    sawRobotIO1394-MTML-22723.json
    sawRobotIO1394-MTML-gripper-22723.json
    sawRobotIO1394-MTMR-22403.json
    sawRobotIO1394-MTMR-gripper-22403.json
    sawRobotIO1394-PSM1-327598.json
    sawRobotIO1394-PSM1-327598-PotentiometerLookupTable.json
    sawRobotIO1394-PSM2-27374.json
    sawOpenXR-oak-unixfd.json
    sawOpenXR-pybullet-dual-console.json
    stereo_alignment.json
    stereo_alignment_oak.json
    control_panel_console.json
    control_panel_Meta.json
    stereo_display.json
    stereo_display_oak.json
    stereo_display_openxr_oak.json
    stereo_display_simulator_console.json
    stereo_display_simulator_meta.json
    stereo_display_simulator.json
    stereo_source.json
    system-OpenXR-PSM1-PSM2-OAK.json
    newton_patient_cart.yaml
    pybullet_patient_cart.yaml
    system-MTML.json
    system-MTMR.json
    system-MTML-MTMR-patient-cart-ROS.json
    system-MTML-MTMR-OpenXR-patient-cart-ROS.json
    system-MTMR-PSM2-MTML-PSM1-Teleop.json
    system-Haply-MTMR-PSM2-MTML-PSM1-Teleop.json
    sawHaplyService-IROS26-MTMR.json
    system-PSM1.json
  DESTINATION share/${PROJECT_NAME}
)

install(
  PROGRAMS preview_oak.py
  DESTINATION lib/${PROJECT_NAME}
)

install(
  DIRECTORY launch
  DESTINATION share/${PROJECT_NAME}
)

install(FILES LICENSE DESTINATION share/${PROJECT_NAME})

ament_package()
