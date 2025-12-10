file(GLOB_RECURSE ALL_SOURCES 
    "*.c"
    "*.cpp"
)

idf_component_register(
    SRCS ${ALL_SOURCES}
    INCLUDE_DIRS "." "ui"
)
