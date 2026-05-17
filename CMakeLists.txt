cmake_minimum_required(VERSION 3.20)
project(eliott-physics-3d VERSION 1.0.0 LANGUAGES CXX)

if(TARGET eliott-physics-3d)
    return()
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# --- Lib statique ---
add_library(eliott-physics-3d STATIC
    src/PhysicsWorld3D.cpp
)

target_include_directories(eliott-physics-3d PUBLIC
    include/
)

# eliott-math est header-only (INTERFACE), il doit être ajouté avant ce module
# quand utilisé en standalone, décommenter les lignes suivantes :
# add_subdirectory(../eliott-math ${CMAKE_BINARY_DIR}/eliott-math)

target_link_libraries(eliott-physics-3d PUBLIC
    eliott-math
)
