# ═══════════════════════════════════════════════════════════════════════
#  androidApp/src/main/cpp/CMakeLists.txt — AGP-driven NDK build.
#
#  AGP runs this once per ABI declared in `defaultConfig.ndk.abiFilters`
#  (currently x86_64 only — add arm64-v8a for real devices).  The result
#  goes to:
#    androidApp/build/intermediates/cxx/.../<abi>/libapp7_domain.so
#  and is packaged into the APK at lib/<abi>/libapp7_domain.so.
#
#  Path math (from this file to the dev folder root):
#    androidApp/src/main/cpp/ → ../../../../   (4 ..)
#  Then `domain-core/` is the sibling of `androidApp/`.
# ═══════════════════════════════════════════════════════════════════════
cmake_minimum_required(VERSION 3.22.1)
project(app7_domain_android C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

# Pull the shared C projection.  `add_subdirectory` defines the
# `app7_domain_core` OBJECT target and the convenience `app7_domain_static`
# STATIC wrapper; we link the static one into our SHARED library.
set(DOMAIN_CORE ${CMAKE_CURRENT_SOURCE_DIR}/../../../../domain-core)
add_subdirectory(${DOMAIN_CORE} ${CMAKE_BINARY_DIR}/domain-core)

add_library(app7_domain SHARED
    ${DOMAIN_CORE}/jni/app7_domain_jni.c
)
target_link_libraries(app7_domain PRIVATE app7_domain_static)
target_compile_options(app7_domain PRIVATE -Wall -Wextra -Werror -Os)

# Android's `log` lib — not strictly needed for Phase 3a (no __android_log
# calls in the shim) but cheap to link for future debugging.
find_library(log-lib log)
if(log-lib)
    target_link_libraries(app7_domain PRIVATE ${log-lib})
endif()
