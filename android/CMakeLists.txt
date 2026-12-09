cmake_minimum_required(VERSION 3.22)
project(aom_native LANGUAGES C CXX)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Fuentes completas del motor compartidas con el build principal.
# El target Android incluye además los puentes nativos y el decodificador multimedia.
add_library(aom_native SHARED
    ../src/assets/bar_archive.cpp
    ../src/assets/brg_model.cpp
    ../src/assets/ddt_texture.cpp
    ../src/assets/cube_map.cpp
    ../src/assets/xmb_parser.cpp

    ../src/audio/opensl_engine.cpp

    ../src/aom/campaign_select_system.cpp
    ../src/aom/protox_parser.cpp

    ../src/engine/engine.cpp
    ../src/engine/engine_assets.cpp
    ../src/engine/engine_campaign.cpp
    ../src/engine/engine_gameplay.cpp
    ../src/engine/engine_hud.cpp
    ../src/engine/engine_input.cpp
    ../src/engine/engine_menus.cpp
    ../src/engine/engine_multiplayer.cpp
    ../src/engine/engine_options_menu.cpp
    ../src/engine/engine_particles.cpp
    ../src/engine/engine_save_load.cpp
    ../src/engine/engine_states.cpp
    ../src/engine/engine_terrain.cpp
    ../src/engine/ui_from_xmb.cpp

    ../src/renderer/gles_renderer.cpp
    ../src/renderer/camera_track.cpp

    ../src/ui/ui.cpp
    ../src/ui/ui_layout.cpp
    ../src/ui/button_set.cpp
    ../src/ui/menu_system.cpp

    ../src/ai/ai_system.cpp

    ../src/video/video_player.cpp
    ../src/video/media_decoder.cpp

    ../src/anim/animation_system.cpp
    ../src/anim/grn_animation.cpp
    ../src/anim/prt_particle.cpp

    ../src/graphics/lighting.cpp
    ../src/graphics/gfx_config.cpp

    ../src/campaign/campaign.cpp
    ../src/campaign/campaign_mission.cpp

    ../src/data/game_data.cpp
    ../src/data/water_bodies.cpp
    ../src/data/unit_transform.cpp
    ../src/data/proto_unit.cpp
    ../src/data/major_god.cpp
    ../src/data/sound_def.cpp

    ../src/fonts/font_system.cpp

    ../src/game/god_powers.cpp
    ../src/game/scenario_trigger.cpp
    ../src/game/game_systems.cpp
    ../src/game/save_load.cpp
    ../src/game/victory.cpp

    ../src/locale/localization.cpp
    ../src/network/network_manager.cpp

    ../src/platform/android/native_activity.cpp
    ../src/platform/touch_input.cpp

    ../third_party/stb_image.c
    ../third_party/stb_truetype.c
)

target_include_directories(aom_native PRIVATE
    ../include
    ../third_party
    ../third_party/glm
    ../third_party/ndk-include
)

target_compile_definitions(aom_native PRIVATE __ANDROID__)

find_library(ANDROID_LIB android)
find_library(LOG_LIB log)
find_library(EGL_LIB EGL)
find_library(GLES_LIB GLESv3)
find_library(Z_LIB z)
find_library(OPENSL_LIB OpenSLES)
find_library(MEDIA_NDK_LIB mediandk)
find_library(DL_LIB dl)

target_link_libraries(aom_native PRIVATE
    ${ANDROID_LIB}
    ${LOG_LIB}
    ${EGL_LIB}
    ${GLES_LIB}
    ${Z_LIB}
    ${OPENSL_LIB}
    ${MEDIA_NDK_LIB}
    ${DL_LIB}
)
