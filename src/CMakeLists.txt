configure_file(
    pxr/usdLod/pxr.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/pxr/usdLod/pxr.h
    @ONLY
)

add_library(usdLod
    pxr/usdLod/distanceHeuristic.cpp
    pxr/usdLod/distanceHeuristicQuery.cpp
    pxr/usdLod/heuristic.cpp
    pxr/usdLod/heuristicQuery.cpp
    pxr/usdLod/overrideAPI.cpp
    pxr/usdLod/rootAPI.cpp
    pxr/usdLod/screenSizeHeuristic.cpp
    pxr/usdLod/screenSizeHeuristicQuery.cpp
    pxr/usdLod/tokens.cpp
)

target_include_directories(usdLod
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

# Compile features can only raise the effective standard, so this can't be
# undercut by a toolchain file that pre-sets CMAKE_CXX_STANDARD lower.
target_compile_features(usdLod PUBLIC cxx_std_17)

target_link_libraries(usdLod
    PUBLIC
        pxr::tf
        pxr::gf
        pxr::vt
        pxr::sdf
        pxr::usd
        pxr::usdGeom
)

if(SKBUILD AND APPLE)
    set_target_properties(usdLod PROPERTIES INSTALL_RPATH "@loader_path")
elseif(SKBUILD AND NOT WIN32)
    set_target_properties(usdLod PROPERTIES INSTALL_RPATH "$ORIGIN")
elseif(NOT WIN32)
    set_target_properties(usdLod PROPERTIES INSTALL_RPATH_USE_LINK_PATH TRUE)
endif()

if(BUILD_PYTHON_BINDINGS)
    target_sources(usdLod
        PRIVATE
            pxr/usdLod/moduleDeps.cpp
    )

    target_link_libraries(usdLod
        PUBLIC
            pxr::boost-python
    )

    add_subdirectory(python)
endif()

if (ENABLE_PRECOMPILED_HEADERS)
    target_precompile_headers(usdLod
        PRIVATE
            pxr/usdLod/pch.h
    )
endif()

if(MSVC)
    target_compile_options(usdLod PRIVATE /bigobj)
endif()

set_target_properties(usdLod
    PROPERTIES
        POSITION_INDEPENDENT_CODE ON
        OUTPUT_NAME "PxrUsdLod"
)

target_compile_definitions(usdLod
    PRIVATE
        USDLOD_EXPORTS=1
        MFB_PACKAGE_MODULE=UsdLod
        MFB_PACKAGE_NAME=usdLod
        MFB_ALT_PACKAGE_NAME=usdLod
)

if(SKBUILD)
    set(_lib_prefix "../../.libs/")
    set(_build_dir "../pluginfo/usdLod/resources")
else()
    set(_lib_prefix "../../")
    set(_build_dir "usd/usdLod/resources")
endif()

set(PLUG_INFO_LIBRARY_PATH "${_lib_prefix}$<TARGET_FILE_NAME:usdLod>")
configure_file(pxr/usdLod/plugInfo.json plugInfo.json @ONLY)

file(
    GENERATE
    OUTPUT "$<TARGET_FILE_DIR:usdLod>/usd/usdLod/resources/plugInfo_$<CONFIG>.json"
    INPUT "${CMAKE_CURRENT_BINARY_DIR}/plugInfo.json"
)

# The schema registry reads generatedSchema.usda next to plugInfo.json.
add_custom_command(TARGET usdLod POST_BUILD
    COMMAND "${CMAKE_COMMAND}" -E copy_if_different
        "${CMAKE_CURRENT_SOURCE_DIR}/pxr/usdLod/generatedSchema.usda"
        "$<TARGET_FILE_DIR:usdLod>/usd/usdLod/resources/generatedSchema.usda"
)

install(
    FILES "$<TARGET_FILE_DIR:usdLod>/usd/usdLod/resources/plugInfo_$<CONFIG>.json"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}"
    RENAME plugInfo.json
)

install(
    FILES pxr/usdLod/generatedSchema.usda
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}"
)

install(
    FILES pxr/usdLod/schema.usda
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/${_build_dir}/usdLod"
)

target_sources(usdLod
    PUBLIC
        FILE_SET public_headers
        TYPE HEADERS
        BASE_DIRS
            ${CMAKE_CURRENT_SOURCE_DIR}
            ${CMAKE_CURRENT_BINARY_DIR}
        FILES
            ${CMAKE_CURRENT_BINARY_DIR}/pxr/usdLod/pxr.h
            pxr/usdLod/api.h
            pxr/usdLod/distanceHeuristic.h
            pxr/usdLod/distanceHeuristicQuery.h
            pxr/usdLod/heuristic.h
            pxr/usdLod/heuristicQuery.h
            pxr/usdLod/overrideAPI.h
            pxr/usdLod/rootAPI.h
            pxr/usdLod/screenSizeHeuristic.h
            pxr/usdLod/screenSizeHeuristicQuery.h
            pxr/usdLod/tokens.h
)

install(
    TARGETS usdLod EXPORT ${PROJECT_NAME}
    FILE_SET public_headers
    RUNTIME DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

install(EXPORT ${PROJECT_NAME}
    FILE pxr-usd-lod-targets.cmake
    NAMESPACE pxr::
    DESTINATION ${CMAKE_INSTALL_DATAROOTDIR}/cmake/pxr-usd-lod
)
