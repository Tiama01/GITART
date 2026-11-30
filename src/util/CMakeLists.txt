add_library(gitartUtil Path.cpp Debug.h Debug.cpp)

target_link_libraries(gitartUtil Qt6::Core)
target_include_directories(gitartUtil INTERFACE ${CMAKE_CURRENT_SOURCE_DIR})

set_target_properties(gitartUtil PROPERTIES AUTOMOC ON)
