# Copyright (c) 2014-2018, The Monero Project
# 
# All rights reserved.
# 
# Redistribution and use in source and binary forms, with or without modification, are
# permitted provided that the following conditions are met:
# 
# 1. Redistributions of source code must retain the above copyright notice, this list of
#    conditions and the following disclaimer.
# 
# 2. Redistributions in binary form must reproduce the above copyright notice, this list
#    of conditions and the following disclaimer in the documentation and/or other
#    materials provided with the distribution.
# 
# 3. Neither the name of the copyright holder nor the names of its contributors may be
#    used to endorse or promote products derived from this software without specific
#    prior written permission.
# 
# THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY
# EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF
# MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL
# THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
# SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
# PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
# INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT,
# STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF
# THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
# 
# Parts of this file are originally copyright (c) 2012-2013 The Cryptonote developers


# This is broken up into two parts: first we check for miniupnp, compile it if we can't
# find it, and thereafter we check for libunbound, and compile it if we can't find it.
# We always compile if we are building statically to reduce static dependency issues...
# ...except for FreeBSD, because FreeBSD is a special case that doesn't play well with
# others.

find_package(Miniupnpc REQUIRED)

message(STATUS "Using in-tree miniupnpc")

# Defensive option to always build the static miniupnpc library target used by this project.
set(UPNPC_BUILD_STATIC ON CACHE BOOL "Build static miniupnpc library" FORCE)
# Do not build the shared miniupnpc library target.
set(UPNPC_BUILD_SHARED OFF CACHE BOOL "Build shared miniupnpc library" FORCE)
# Do not build miniupnpc test executables.
set(UPNPC_BUILD_TESTS OFF CACHE BOOL "Build miniupnpc test executables" FORCE)
# Do not build miniupnpc sample executables.
set(UPNPC_BUILD_SAMPLE OFF CACHE BOOL "Build miniupnpc sample executables" FORCE)

add_subdirectory(miniupnp/miniupnpc)

set_property(TARGET libminiupnpc-static PROPERTY FOLDER "external")
if(MSVC)
  set_property(TARGET libminiupnpc-static APPEND_STRING PROPERTY COMPILE_FLAGS " -wd4244 -wd4267")
elseif(NOT MSVC)
  set_property(TARGET libminiupnpc-static APPEND_STRING PROPERTY COMPILE_FLAGS " -Wno-undef -Wno-unused-result -Wno-unused-value")
endif()

set(UPNP_LIBRARIES "libminiupnpc-static" PARENT_SCOPE)

find_package(Unbound)

if(NOT UNBOUND_INCLUDE_DIR OR STATIC)
  # Download the unbound release tarball from NLnetLabs, check it against the
  # pinned SHA-256, and build a static libunbound with unbound's own autotools
  # build. The release tarball ships the generated config parser, so flex and
  # bison are not needed, but only when configure runs inside the extracted
  # source (it looks for util/configlexer.c relative to the current directory).
  # unbound's configure requires the expat headers even though libunbound does
  # not use expat.
  set(UNBOUND_VERSION 1.26.3)
  set(UNBOUND_SHA256 9a5d920d9bfbfda561a9e14fad286f3d76906d037c5a152c75c895539da5df04)
  set(UNBOUND_TARBALL_URL "https://nlnetlabs.nl/downloads/unbound/unbound-${UNBOUND_VERSION}.tar.gz"
    CACHE STRING "Where to get unbound-${UNBOUND_VERSION}.tar.gz; a local path works for offline builds. It must match the pinned SHA-256.")

  find_path(UNBOUND_EXPAT_INCLUDE_DIR expat.h)
  if(NOT UNBOUND_EXPAT_INCLUDE_DIR)
    die("Building libunbound needs the expat headers (libexpat1-dev or equivalent).")
  endif()
  get_filename_component(UNBOUND_EXPAT_PREFIX "${UNBOUND_EXPAT_INCLUDE_DIR}" DIRECTORY)
  # Build against the same OpenSSL as the rest of Ryo.
  get_filename_component(UNBOUND_SSL_PREFIX "${OPENSSL_INCLUDE_DIR}" DIRECTORY)

  set(UNBOUND_PREFIX "${CMAKE_CURRENT_BINARY_DIR}/unbound-install")
  set(UNBOUND_STATIC_LIBRARY "${UNBOUND_PREFIX}/lib/libunbound.a")

  # configure and make run in an MSYS2 shell on Windows and need POSIX paths there:
  # make cannot handle a drive letter (D:/...) in paths it is given.
  if(CMAKE_HOST_WIN32)
    find_program(UNBOUND_CYGPATH cygpath)
  endif()
  foreach(var UNBOUND_SSL_PREFIX UNBOUND_EXPAT_PREFIX CMAKE_C_COMPILER)
    set(${var}_SH "${${var}}")
    if(UNBOUND_CYGPATH)
      execute_process(COMMAND "${UNBOUND_CYGPATH}" -u "${${var}}"
        OUTPUT_VARIABLE ${var}_SH OUTPUT_STRIP_TRAILING_WHITESPACE)
    endif()
  endforeach()

  set(UNBOUND_CONFIGURE_ARGS
    --disable-shared --enable-static --with-pic --with-libunbound-only --disable-flto
    "--with-ssl=${UNBOUND_SSL_PREFIX_SH}" "--with-libexpat=${UNBOUND_EXPAT_PREFIX_SH}"
    "CC=${CMAKE_C_COMPILER_SH}")
  if(CMAKE_CROSSCOMPILING)
    # Native builds let configure detect the platform; cross builds (e.g. Android) must name it.
    if(CMAKE_C_COMPILER_TARGET)
      set(UNBOUND_HOST "${CMAKE_C_COMPILER_TARGET}")
    else()
      execute_process(COMMAND "${CMAKE_C_COMPILER}" -dumpmachine
        OUTPUT_VARIABLE UNBOUND_HOST OUTPUT_STRIP_TRAILING_WHITESPACE)
    endif()
    list(APPEND UNBOUND_CONFIGURE_ARGS "--host=${UNBOUND_HOST}")
  endif()
  if(CMAKE_GENERATOR MATCHES "Makefiles")
    set(UNBOUND_MAKE "$(MAKE)")  # share the parent make's job server
  else()
    find_program(UNBOUND_MAKE NAMES gmake make)
    if(NOT UNBOUND_MAKE)
      die("Building libunbound needs make.")
    endif()
  endif()

  # Keep the archive's file times: if the generated parser looked older than its
  # .lex/.y source, make would try to regenerate it with flex and bison.
  set(UNBOUND_DOWNLOAD_ARGS "")
  if(NOT CMAKE_VERSION VERSION_LESS 3.24)
    set(UNBOUND_DOWNLOAD_ARGS DOWNLOAD_EXTRACT_TIMESTAMP TRUE)
  endif()

  # Copy the two files Ryo needs instead of running "make install": unbound's
  # install rules do not quote the prefix, so they fail if the build path has a
  # space. Nothing is installed to configure's default prefix.
  include(ExternalProject)
  ExternalProject_Add(unbound_build
    URL "${UNBOUND_TARBALL_URL}"
    URL_HASH "SHA256=${UNBOUND_SHA256}"
    DOWNLOAD_NAME "unbound-${UNBOUND_VERSION}.tar.gz"
    DOWNLOAD_NO_PROGRESS 1
    ${UNBOUND_DOWNLOAD_ARGS}
    INSTALL_DIR "${UNBOUND_PREFIX}"
    BUILD_IN_SOURCE 1
    CONFIGURE_COMMAND sh ./configure ${UNBOUND_CONFIGURE_ARGS}
    BUILD_COMMAND ${UNBOUND_MAKE}
    INSTALL_COMMAND "${CMAKE_COMMAND}" -E make_directory "${UNBOUND_PREFIX}/lib" "${UNBOUND_PREFIX}/include"
    COMMAND "${CMAKE_COMMAND}" -E copy <SOURCE_DIR>/.libs/libunbound.a "${UNBOUND_STATIC_LIBRARY}"
    COMMAND "${CMAKE_COMMAND}" -E copy <SOURCE_DIR>/unbound.h "${UNBOUND_PREFIX}/include/unbound.h"
    BUILD_BYPRODUCTS "${UNBOUND_STATIC_LIBRARY}")
  file(MAKE_DIRECTORY "${UNBOUND_PREFIX}/include")

  set(UNBOUND_LINK_DEPS ${OPENSSL_LIBRARIES} ${CMAKE_THREAD_LIBS_INIT})
  if(WIN32)
    list(APPEND UNBOUND_LINK_DEPS iphlpapi ws2_32 crypt32)
  endif()
  add_library(unbound STATIC IMPORTED GLOBAL)
  set_target_properties(unbound PROPERTIES
    IMPORTED_LOCATION "${UNBOUND_STATIC_LIBRARY}"
    INTERFACE_LINK_LIBRARIES "${UNBOUND_LINK_DEPS}")
  add_dependencies(unbound unbound_build)

  if(INSTALL_VENDORED_LIBUNBOUND)
    install(FILES "${UNBOUND_STATIC_LIBRARY}" DESTINATION lib)
  endif()

  message(STATUS "Building libunbound ${UNBOUND_VERSION} from ${UNBOUND_TARBALL_URL} (static)")
  set(UNBOUND_STATIC true PARENT_SCOPE)
  set(UNBOUND_INCLUDE "${UNBOUND_PREFIX}/include" PARENT_SCOPE)
  set(UNBOUND_LIBRARY unbound PARENT_SCOPE)
  set(UNBOUND_LIBRARY_DIRS "" PARENT_SCOPE)
  # Targets that compile against unbound.h must wait for the build to install it.
  set(UNBOUND_BUILD_TARGET unbound_build PARENT_SCOPE)
else()
  message(STATUS "Found libunbound include (unbound.h) in ${UNBOUND_INCLUDE_DIR}")
  if(UNBOUND_LIBRARIES)
    message(STATUS "Found libunbound shared library")
    set(UNBOUND_STATIC false PARENT_SCOPE)
    set(UNBOUND_INCLUDE ${UNBOUND_INCLUDE_DIR} PARENT_SCOPE)
    set(UNBOUND_LIBRARY ${UNBOUND_LIBRARIES} PARENT_SCOPE)
    set(UNBOUND_LIBRARY_DIRS "" PARENT_SCOPE)
  else()
    die("Found libunbound includes, but could not find libunbound library. Please make sure you have installed libunbound or libunbound-dev or the equivalent")
  endif()
endif()

add_subdirectory(db_drivers)
# fmt is shipped as subtree
add_subdirectory(fmt)
