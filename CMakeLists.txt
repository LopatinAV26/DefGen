cmake_minimum_required(VERSION 3.28)
project(DefGen VERSION 0.1 LANGUAGES C CXX)

include(FetchContent)

set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
set(wxBUILD_SHARED OFF CACHE BOOL "Build wxWidgets statically" FORCE)
set(wxBUILD_INSTALL OFF CACHE BOOL "Skip installation of bundled wxWidgets" FORCE)
set(wxUSE_WEBVIEW OFF CACHE BOOL "DefGen does not use wxWebView")
set(wxUSE_MEDIACTRL OFF CACHE BOOL "DefGen does not use wxMediaCtrl")
set(wxUSE_OPENGL OFF CACHE BOOL "DefGen does not use wxGLCanvas")
set(wxUSE_LIBSDL OFF CACHE BOOL "DefGen does not use SDL audio")

FetchContent_Declare(wxWidgets
    URL https://github.com/wxWidgets/wxWidgets/releases/download/v3.2.12/wxWidgets-3.2.12.tar.bz2
    URL_HASH SHA256=a62719bb5e1dcc41c1a6fc1eecd499c7ee8521f70402c7b1bb3342a1e16344e0
    TLS_VERIFY TRUE
    EXCLUDE_FROM_ALL
)
FetchContent_Declare(sqlite
    URL https://sqlite.org/2026/sqlite-amalgamation-3530400.zip
    URL_HASH SHA256=1e71ddf93849c6a6ecf58b827c0692073d2dd7ee40196158068f7b29f422e87d
    TLS_VERIFY TRUE
)
FetchContent_MakeAvailable(wxWidgets sqlite)

find_package(Threads REQUIRED)
add_library(defgen_sqlite STATIC "${sqlite_SOURCE_DIR}/sqlite3.c")
target_include_directories(defgen_sqlite PUBLIC "${sqlite_SOURCE_DIR}")
target_compile_definitions(defgen_sqlite PRIVATE SQLITE_OMIT_LOAD_EXTENSION)
target_link_libraries(defgen_sqlite PRIVATE Threads::Threads)
if(UNIX)
    target_link_libraries(defgen_sqlite PRIVATE m)
endif()

set(defgen_sources
    main.cpp
    myApp.cpp
    myApp.h
    myFrame.cpp
    myFrame.h
    widget.cpp
    widget.h
    weld.cpp
    weld.h
    defect.cpp
    defect.h
    database.cpp
    database.h
)
add_executable(DefGen WIN32 ${defgen_sources})
target_compile_features(DefGen PRIVATE cxx_std_17)
target_link_libraries(DefGen PRIVATE wx::core wx::base defgen_sqlite)
if(MSVC)
    target_compile_options(DefGen PRIVATE /utf-8)
elseif(MINGW)
    target_link_options(DefGen PRIVATE -static)
endif()

set(defgen_database "${CMAKE_CURRENT_SOURCE_DIR}/data.db")
add_custom_target(defgen_data
    COMMAND "${CMAKE_COMMAND}" -E make_directory "$<TARGET_FILE_DIR:DefGen>"
    COMMAND "${CMAKE_COMMAND}" -E copy_if_different
        "${defgen_database}" "$<TARGET_FILE_DIR:DefGen>/data.db"
    VERBATIM
)
add_dependencies(DefGen defgen_data)

install(TARGETS DefGen RUNTIME DESTINATION .)
install(FILES "${defgen_database}" DESTINATION .)
