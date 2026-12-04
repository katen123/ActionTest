set(PRJ_EXE_NAME HelloWorld)
project(${PRJ_EXE_NAME} LANGUAGES CXX)

add_executable(${PRJ_EXE_NAME} main.cpp)

set_target_properties(${PRJ_EXE_NAME} PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin/$<CONFIG>"
    FOLDER "app")

include(GNUInstallDirs)
install(TARGETS ${PRJ_EXE_NAME}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
