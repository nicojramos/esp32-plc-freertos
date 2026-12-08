idf_component_register(
    SRCS
        "ESP32_FreeRTOS.c"
        "board_esp32.c"
        "control_state.c"
        "oled_display.c"
        "web_ui.c"
    INCLUDE_DIRS "."
)
