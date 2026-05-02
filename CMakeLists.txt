idf_component_register(
    SRCS
        "src/server.cpp"
        "src/request.cpp"
        "src/response.cpp"
    INCLUDE_DIRS "include"
    REQUIRES esp_http_server
)
