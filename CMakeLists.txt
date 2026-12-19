project(libffi)

cmake_minimum_required(VERSION 3.13)

enable_language(C ASM)

if(COMMAND cmake_policy)
	cmake_policy(SET CMP0003 NEW)
endif(COMMAND cmake_policy)

add_definitions(-DHAVE_STDINT_H=1)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -nostdinc -D__DARWIN_UNIX03 -fPIC -w")
set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -nostdlib")

include_directories(${CMAKE_CURRENT_SOURCE_DIR}/darwin/include)
include_directories(${CMAKE_CURRENT_SOURCE_DIR}/include)

set(ffi_SRCS
	src/closures.c
	src/tramp.c
	# src/debug.c
	# src/dlmalloc.c
	src/java_raw_api.c
	src/prep_cif.c
	src/raw_api.c
	src/types.c

	src/x86/sysv.S
	src/x86/ffi.c
	src/x86/ffi64.c
	src/x86/unix64.S
	src/x86/ffiw64.c
	src/x86/win64.S

	src/arm/sysv.S
	src/arm/ffi.c

	src/aarch64/sysv.S
	src/aarch64/ffi.c
)

set(DYLIB_INSTALL_NAME "/usr/lib/libffi.dylib")
set(DYLIB_COMPAT_VERSION "1.0.0")
set(DYLIB_CURRENT_VERSION "1.0.0")

add_darling_library(ffi SHARED ${ffi_SRCS})
target_link_libraries(ffi system)
make_fat(ffi)

install(TARGETS ffi DESTINATION libexec/darling/usr/lib)

# Mirrors the "libffi-trampolines" target of libffi.xcodeproj: closures.c
# dlopen()s this dylib on arm64 (FFI_TRAMPOLINE_WHOLE_DYLIB) and remaps
# its pages as trampoline tables. Its layout is checked by
# check-trampolines-dylib.py, so it holds only aarch64/trampoline.S and
# links no libraries. x86_64 uses no trampoline table.
if (TARGET_ARM64)
	set(DYLIB_INSTALL_NAME "/usr/lib/libffi-trampolines.dylib")
	set(DYLIB_COMPAT_VERSION "1.0.0")
	set(DYLIB_CURRENT_VERSION "1.0.0")

	add_darling_library(ffi-trampolines SHARED src/aarch64/trampoline.S)
	# An assembly-only target gets no link rule from CMake: the C linker front end links it.
	set_target_properties(ffi-trampolines PROPERTIES LINKER_LANGUAGE C)
	set_property(TARGET ffi-trampolines APPEND_STRING PROPERTY LINK_FLAGS
		" -Wl,-allowable_client,! -Wl,-not_for_dyld_shared_cache -Wl,-no_compact_unwind")
	make_fat(ffi-trampolines)

	install(TARGETS ffi-trampolines DESTINATION libexec/darling/usr/lib)
endif (TARGET_ARM64)
