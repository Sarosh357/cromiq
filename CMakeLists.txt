cmake_minimum_required(VERSION 3.21)

project(cromiq VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_compile_definitions(NOMINMAX WIN32_LEAN_AND_MEAN)

find_package(wil CONFIG REQUIRED)
find_package(nlohmann_json CONFIG REQUIRED)

add_executable(cromiq
    src/main.cpp
    src/resources.rc
)


target_link_libraries(cromiq
    PRIVATE
        WIL::WIL
        nlohmann_json::nlohmann_json
)

option(CROMIQ_BUILD_SPIKES "Build standalone API spikes" OFF)
if(CROMIQ_BUILD_SPIKES AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/spikes/CMakeLists.txt")
    add_subdirectory(spikes)
endif()
