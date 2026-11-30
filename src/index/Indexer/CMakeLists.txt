add_executable(
  gitart-indexer
  main.cpp
  indexer.cpp
  diffgrabber.cpp
  map.cpp
  reduce.cpp
  resultwriter.cpp
  common.cpp
  lexerpool.cpp
  idstorage.cpp)
target_link_libraries(gitart-indexer index)
target_compile_definitions(gitart-indexer
                           PRIVATE GITART_VERSION="${GITART_VERSION}")

set_target_properties(gitart-indexer PROPERTIES RUNTIME_OUTPUT_DIRECTORY
                                                 $<TARGET_FILE_DIR:gitart>)

if(APPLE)
  set_target_properties(
    gitart-indexer PROPERTIES INSTALL_RPATH
                               "/usr/local/qt;@loader_path/../Frameworks")
else()
  if(WIN32)
    target_link_libraries(gitart-indexer Dbghelp.lib)
  elseif(NOT FLATAPK)
    set_target_properties(gitart-indexer PROPERTIES INSTALL_RPATH "$ORIGIN")
  endif()

  install(
    TARGETS gitart-indexer
    DESTINATION ${CMAKE_INSTALL_BINDIR}
    COMPONENT ${GITART_NAME})
endif()
