cmake_minimum_required (VERSION 3.12.0)
project (jo_clojure CXX)

# if(CMAKE_CXX_COMPILER_ID MATCHES "Clang" OR 
#    CMAKE_CXX_COMPILER_ID MATCHES "AppleClang" OR
#    CMAKE_CXX_COMPILER_ID MATCHES "GNU")
#     add_compile_options(-fno-rtti)
# endif()

set(CMAKE_CXX_STANDARD 23)

add_executable(jclj "jo_clojure.cpp")

target_include_directories(jclj PRIVATE ext)

if(MSYS)
    set(IS_UNIX 1)
    set(IS_MSYS 1)
elseif(MINGW)
    set(IS_UNIX 1)
    set(IS_MSYS 1)
elseif(CMAKE_SYSTEM_NAME STREQUAL "MSYS")
    set(IS_UNIX 1)
elseif(WIN32)
    set(IS_UNIX 0)
    set(IS_WIN 1)
else()
    set(IS_UNIX 1)
endif()

if(IS_UNIX)
    # CXXFLAGS=-std=c++17 -Iext -DNO_SOKOL -DNO_MYSQL -DNO_NFD

    target_compile_definitions(jclj PRIVATE -DNO_MYSQL -DNO_SOKOL -DNO_NFD)
    target_compile_options(jclj PRIVATE -O3 -fexceptions)
    target_link_libraries(jclj PRIVATE pthread)

    if(IS_MSYS)
    	target_link_libraries(jclj PRIVATE wsock32)
    	target_link_libraries(jclj PRIVATE ws2_32.lib)
    endif()

elseif(IS_WIN)
    # cl /O2 /Zi /Iext /DNO_MYSQL jo_clojure.cpp imgui/imgui.cpp imgui/imgui_widgets.cpp imgui/imgui_draw.cpp imgui/imgui_tables.cpp imgui/imgui_demo.cpp /EHsc- /D_CRT_SECURE_NO_WARNINGS OLE32.LIB 

    target_sources(jclj
        PRIVATE
            imgui/imgui.cpp
            imgui/imgui_widgets.cpp
            imgui/imgui_draw.cpp
            imgui/imgui_tables.cpp
            imgui/imgui_demo.cpp
    )

    target_compile_options(jclj PRIVATE /O2 /Zi /EHsc-)
    target_compile_definitions(jclj PRIVATE -DNO_MYSQL -D_CRT_SECURE_NO_WARNINGS)
    target_link_libraries(jclj PRIVATE OLE32.LIB)
else()
endif()
