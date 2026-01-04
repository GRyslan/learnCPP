cmake_minimum_required(VERSION 3.21)

project(cpp_learn LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(cpp_learn
    main.cpp
    add.cpp
)

# ---- warnings (AFTER project & target exist) ----
if (CMAKE_CXX_COMPILER_ID STREQUAL "Clang")
    target_compile_options(cpp_learn PRIVATE
        -Wall
        -Wextra
        -Wpedantic
        -Werror
        -Wno-c++98-compat
        -Wno-c++98-compat-pedantic
        -Wno-missing-prototypes
        -Wmissing-declarations 
    )
elseif (MSVC)
    target_compile_options(cpp_learn PRIVATE
        /W4
        /WX
    )
endif()
