cmake_minimum_required(VERSION 3.21)
project(flint_crt_atk LANGUAGES C)

# str compare so clang-cl isn't misidentified
if(CMAKE_C_COMPILER_ID STREQUAL "MSVC")
    set(CMAKE_C_STANDARD 17) #tsk tsk
else()
    set(CMAKE_C_STANDARD 23)
endif()

set(CMAKE_C_STANDARD_REQUIRED ON)


if(WIN32)
    find_package(PThreads4W REQUIRED)
    find_package(getopt CONFIG REQUIRED)
endif()

# try vcpkg, else package
find_package(flint CONFIG QUIET)
if(NOT flint_FOUND)
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(FLINT REQUIRED IMPORTED_TARGET flint)
endif()

add_executable(flint_crt_atk main.c)

if(flint_FOUND)
    target_link_libraries(flint_crt_atk PRIVATE flint::flint)
else()
    target_link_libraries(flint_crt_atk PRIVATE PkgConfig::FLINT)
endif()

if(WIN32)
    target_link_libraries(flint_crt_atk PRIVATE $<IF:$<TARGET_EXISTS:getopt::getopt_shared>,getopt::getopt_shared,getopt::getopt_static>)
endif()
