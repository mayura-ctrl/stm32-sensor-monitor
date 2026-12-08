cmake_minimum_required(VERSION 3.16)

project(STM32SensorMonitor C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

add_executable(sensor_monitor
    src/main.c
    src/app.c
)

target_include_directories(sensor_monitor
    PRIVATE include
)

target_compile_options(sensor_monitor
    PRIVATE -Wall -Wextra -Werror
)
