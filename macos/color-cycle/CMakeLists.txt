cmake_minimum_required(VERSION 3.18)

set(LLVM_MOS_PLATFORM nes-nrom)
find_package(llvm-mos-sdk REQUIRED)

project(color-cycle LANGUAGES C)

add_executable(color-cycle main.c)
set_target_properties(color-cycle PROPERTIES SUFFIX .nes)