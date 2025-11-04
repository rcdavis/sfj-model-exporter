project(Editor)

add_executable(Editor
    src/Main.cpp
)

target_compile_features(Editor PRIVATE cxx_std_17)
