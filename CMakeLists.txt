cmake_minimum_required(VERSION 3.10)

project(opengl-tutorial VERSION 0.1)

# The compiled library code is here
add_subdirectory(src)

# The executable code is here
add_subdirectory(apps)

# Find GLFW in standard location
find_package(PkgConfig REQUIRED)
pkg_search_module(GLFW REQUIRED glfw3)

# Add GLAD
add_library(glad STATIC src/glad.c)
target_include_directories(glad PUBLIC include)

add_executable(${PROJECT_NAME} apps/opengl-tutorial.cpp)
target_link_libraries(${PROJECT_NAME} PRIVATE glad ${GLFW_LIBRARIES})

add_executable(exer1 apps/exer1.cpp)
target_link_libraries(exer1 PRIVATE glad ${GLFW_LIBRARIES})

add_executable(exer2 apps/exer2.cpp)
target_link_libraries(exer2 PRIVATE glad ${GLFW_LIBRARIES})

add_executable(exer3 apps/exer3.cpp)
target_link_libraries(exer3 PRIVATE glad ${GLFW_LIBRARIES})

add_executable(shader apps/shader.cpp)
target_link_libraries(shader PRIVATE glad ${GLFW_LIBRARIES})

add_executable(shader-exer1 apps/shader-exer1.cpp)
target_link_libraries(shader-exer1 PRIVATE glad ${GLFW_LIBRARIES})

#add_executable(shader-exer2 apps/shader-exer2.cpp)
#target_link_libraries(shader-exer2 PRIVATE glad ${GLFW_LIBRARIES})
#
#add_executable(shader-exer3 apps/shader-exer3.cpp)
#target_link_libraries(shader-exer3 PRIVATE glad ${GLFW_LIBRARIES})
