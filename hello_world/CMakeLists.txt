cmake_minimum_required(VERSION 3.10)  # 指定CMake最低版本

project(HelloWorld)                  # 项目名称

# 设置C++标准
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 添加可执行文件
add_executable(hello_world src/main.cpp)

# 可选：安装目标（如需）
# install(TARGETS hello_world DESTINATION bin)