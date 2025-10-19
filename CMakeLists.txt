cmake_minimum_required(VERSION 3.10)
project(light_ws2812 LANGUAGES C CXX ASM)

if (NOT DEFINED WS2812_RESET_TIME)
    set(WS2812_RESET_TIME 300)
endif()

if (NOT DEFINED WS2812_PORT)
    set(WS2812_PORT B)
endif()

if (NOT DEFINED WS2812_PIN)
    set(WS2812_PIN 0)
endif()

if (NOT DEFINED WS2812_OUT_DIR)
    set(WS2812_OUT_DIR "${CMAKE_CURRENT_BINARY_DIR}/light_ws2812")
endif()

if (NOT DEFINED WS2812_OUT_INC_DIR)
    set(WS2812_OUT_INC_DIR  "${WS2812_OUT_DIR}/include/light_ws2812")
endif()

set(WS2812_BASE_DIR     "${CMAKE_CURRENT_LIST_DIR}/light_ws2812_AVR")
set(WS2812_SRC_DIR      "${WS2812_BASE_DIR}/Light_WS2812")

file(MAKE_DIRECTORY "${WS2812_OUT_DIR}/include/light_ws2812")
file(COPY_FILE "${WS2812_SRC_DIR}/light_ws2812.h" "${WS2812_OUT_INC_DIR}/light_ws2812.h" ONLY_IF_DIFFERENT)
file(COPY_FILE "${WS2812_SRC_DIR}/light_ws2812.c" "${WS2812_OUT_DIR}/light_ws2812.c" ONLY_IF_DIFFERENT)
configure_file(
    "${WS2812_BASE_DIR}/ws2812_config.h.in"
    "${WS2812_OUT_INC_DIR}/ws2812_config.h"
)

add_library(light_ws2812 "${WS2812_OUT_DIR}/light_ws2812.c")
target_include_directories(light_ws2812 
    PRIVATE     "${WS2812_OUT_INC_DIR}"
    INTERFACE   "${WS2812_OUT_DIR}/include"
)