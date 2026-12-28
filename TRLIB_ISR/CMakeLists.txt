cmake_minimum_required(VERSION 3.16)
project(TRLIB_ISR LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 网络通信基础库：Poller(epoll/select) / 事件调度 / 线程池 / 定时器 / 日志
file(GLOB BASE_SOURCES "Base/*.cpp")
add_library(trlib_base STATIC ${BASE_SOURCES})
target_include_directories(trlib_base PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/Base)
target_link_libraries(trlib_base PUBLIC pthread)

# 主程序：ISR 服务器（App）+ 设备驱动（Driver）
file(GLOB APP_SOURCES "App/*.cpp")
file(GLOB DRIVER_SOURCES "Driver/*.cpp")
add_executable(trlib_isr ${APP_SOURCES} ${DRIVER_SOURCES})
target_include_directories(trlib_isr PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/App
    ${CMAKE_CURRENT_SOURCE_DIR}/Driver
)
target_link_libraries(trlib_isr PRIVATE trlib_base)
