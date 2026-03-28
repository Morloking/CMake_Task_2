cmake_minimum_required(VERSION 4.2.1)

project(my_figures_project)

add_executable(my_figures_programm
    ${CMAKE_CURRENT_SOURCE_DIR}/main.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/figure.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/figure.h
    ${CMAKE_CURRENT_SOURCE_DIR}/triangle.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/triangle.h
    ${CMAKE_CURRENT_SOURCE_DIR}/rectangular_triangle.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/rectangular_triangle.h
    ${CMAKE_CURRENT_SOURCE_DIR}/isosceles_triangle.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/isosceles_triangle.h
    ${CMAKE_CURRENT_SOURCE_DIR}/equilateral_triangle.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/equilateral_triangle.h
    ${CMAKE_CURRENT_SOURCE_DIR}/quadrangle.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/quadrangle.h
    ${CMAKE_CURRENT_SOURCE_DIR}/rectangle.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/rectangle.h
    ${CMAKE_CURRENT_SOURCE_DIR}/square.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/square.h
    ${CMAKE_CURRENT_SOURCE_DIR}/parallelogram.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/parallelogram.h
    ${CMAKE_CURRENT_SOURCE_DIR}/rhomb.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/rhomb.h
)