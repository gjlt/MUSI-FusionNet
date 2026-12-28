# 文件名: CMakeLists.txt

# 1. 设置 CMake 最低版本和项目信息
cmake_minimum_required(VERSION 3.16)
project(SAP_Project LANGUAGES C CXX)

# 2. 设置 C++ 标准
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 3. 自动查找所有源文件 (比手动列出好得多)
file(GLOB_RECURSE SOURCES "src/*.cpp" "src/*.c")

# 4. 定义最终生成的可执行文件名，并关联源文件
add_executable(modbus_9001 ${SOURCES})

# 5. 指定头文件搜索路径
target_include_directories(modbus_9001 PUBLIC 
    "${CMAKE_CURRENT_SOURCE_DIR}/include"      # 您自己的头文件
    "${CMAKE_CURRENT_SOURCE_DIR}/libmodbus/include" # libmodbus 的头文件
)

# 6. 查找 libmodbus：优先使用系统库（x86_64 本机编译需 apt install libmodbus-dev），
#    找不到时回退到仓库自带的预编译库（32 位 ARM，供交叉编译使用）
find_library(MODBUS_LIB modbus)
if(MODBUS_LIB)
    message(STATUS "Using system libmodbus: ${MODBUS_LIB}")
else()
    message(STATUS "System libmodbus not found, using bundled ARM libmodbus")
    target_link_directories(modbus_9001 PUBLIC
        "${CMAKE_CURRENT_SOURCE_DIR}/libmodbus/lib"
    )
    set(MODBUS_LIB modbus)
endif()

# 7. 链接所需的库
target_link_libraries(modbus_9001
    ${MODBUS_LIB}
    pthread   # 链接多线程库
    m         # 链接数学库 (如果需要，例如使用了 pow)
)

# VVVV 在这里添加下面这行 VVVV
#target_link_options(modbus_9001 PRIVATE -static-libstdc++)

# 8. (可选) 添加一些编译选项
target_compile_options(modbus_9001 PRIVATE -Wall -Wextra)

# 9. 打印输出信息
message(STATUS "Project Name: ${PROJECT_NAME}")
message(STATUS "Compiler: ${CMAKE_CXX_COMPILER}")
message(STATUS "Sources: ${SOURCES}")