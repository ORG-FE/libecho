cmake_minimum_required(VERSION 3.13)
project(echo C)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

option(ECHO_BUILD_TESTS  "Build unit tests"  ON)
option(ECHO_BUILD_EXAMPLES "Build examples"  ON)
option(ECHO_BUILD_BENCH   "Build benchmark"   OFF)

set(ECHO_SOURCES echo.c echo.h)

add_library(echo STATIC ${ECHO_SOURCES})
add_library(echo_shared SHARED ${ECHO_SOURCES})
set_target_properties(echo_shared PROPERTIES OUTPUT_NAME echo)

target_include_directories(echo PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
)
target_compile_definitions(echo PUBLIC _GNU_SOURCE _POSIX_C_SOURCE=200809L)
target_compile_definitions(echo_shared PUBLIC _GNU_SOURCE _POSIX_C_SOURCE=200809L)
target_compile_options(echo PRIVATE -Wall -Wextra -Wpedantic -O2)
target_compile_options(echo_shared PRIVATE -Wall -Wextra -Wpedantic -O2)

# pkg-config
include(GNUInstallDirs)
configure_file(${CMAKE_CURRENT_SOURCE_DIR}/libecho.pc.in
               ${CMAKE_CURRENT_BINARY_DIR}/libecho.pc @ONLY)

install(TARGETS echo echo_shared
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR})
install(FILES echo.h DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
install(FILES ${CMAKE_CURRENT_BINARY_DIR}/libecho.pc
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/pkgconfig)

if(ECHO_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()

if(ECHO_BUILD_EXAMPLES)
    add_subdirectory(examples)
endif()

if(ECHO_BUILD_BENCH)
    add_executable(bench ${CMAKE_CURRENT_SOURCE_DIR}/bench.c)
    target_link_libraries(bench echo)
endif()
