cmake_minimum_required(VERSION 3.20)
project(SuperMarioAdvance4Recomp VERSION 0.0.10 LANGUAGES C CXX)
set(GBARECOMP_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/gbarecomp" CACHE PATH "Shared engine")
include("${GBARECOMP_ROOT}/cmake/GbaGame.cmake")

if(WIN32 OR (UNIX AND NOT ANDROID AND NOT EMSCRIPTEN))
    set(GBARECOMP_ROM_ARCHIVES ON CACHE BOOL "Existing archive-image input support")
endif()
set(GBARECOMP_ENABLE_HQ2X ON CACHE BOOL "Existing HQx display mod")
gbarecomp_add_game(SuperMarioAdvance4Recomp
    CONFIG game.toml DEBUG_PORT 19883 WINDOW_TITLE "SuperMarioAdvance4Recomp"
    SOURCES src/main.cpp src/smb3_extended_view.cpp src/smb3_entity_view.cpp
        src/mods/smb3_adaptive_view_plugin.cpp)
gbarecomp_stage_hq2x(SuperMarioAdvance4Recomp)
if(TARGET gbarecomp_hqx)
    target_sources(SuperMarioAdvance4Recomp PRIVATE src/mods/hqx_plugin.cpp)
endif()
enable_testing()
add_executable(sma4_view_tests
    tests/extended_view_test.cpp
    src/smb3_extended_view.cpp
    src/smb3_entity_view.cpp
    "${GBARECOMP_ROOT}/tools/bios_smoke/dispatch_stub.cpp")
target_include_directories(sma4_view_tests PRIVATE
    src
    "${GBARECOMP_ROOT}/src/runtime")
target_link_gbarecomp_runtime_stack(sma4_view_tests)
add_test(NAME sma4_view_tests COMMAND sma4_view_tests)
