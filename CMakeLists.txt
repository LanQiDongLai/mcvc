cmake_minimum_required(VERSION 3.16)

project(mcvc VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include(CTest)

# 依赖本地 save_parser（默认 ../save_parser，可用 -DMCVC_SAVEPARSER_DIR=... 覆盖）。
include(FetchContent)
if(NOT DEFINED MCVC_SAVEPARSER_DIR)
    set(MCVC_SAVEPARSER_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../save_parser)
endif()
FetchContent_Declare(save_parser SOURCE_DIR ${MCVC_SAVEPARSER_DIR})
FetchContent_MakeAvailable(save_parser)

add_library(mcvc_core STATIC
    src/core/store.cpp
    src/core/wtree.cpp
    src/core/repo.cpp
)
target_include_directories(mcvc_core PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src)
target_link_libraries(mcvc_core PUBLIC save_parser)

add_executable(mcvc_cli src/cli/main.cpp)
set_target_properties(mcvc_cli PROPERTIES OUTPUT_NAME mcvc)
target_link_libraries(mcvc_cli PRIVATE mcvc_core)

if(BUILD_TESTING)
    add_executable(mcvc_test tests/McvcTest.cpp)
    target_link_libraries(mcvc_test PRIVATE mcvc_core)
    add_test(NAME mcvc_test COMMAND mcvc_test)
endif()
