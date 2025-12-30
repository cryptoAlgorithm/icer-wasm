cmake_minimum_required(VERSION 3.30)
project(icer_wasm C)

set(CMAKE_C_STANDARD 11)

add_executable(icer_wasm main.c)

add_subdirectory(Lib/icer_compression)

target_include_directories(icer_wasm PRIVATE
        Lib/icer_compression/lib_icer/inc)
target_link_libraries(icer_wasm PRIVATE icer)

set_target_properties(icer_wasm PROPERTIES OUTPUT_NAME "icer")
set_target_properties(icer_wasm PROPERTIES SUFFIX ".js")

# 4. Define Emscripten-specific link flags
# -s WASM=1: Output WebAssembly
# -s ALLOW_MEMORY_GROWTH=1: Vital for images, allows heap to resize if images are large
# -s EXPORTED_RUNTIME_METHODS: standard JS helper functions
# -s MODULARIZE=1: Wraps output in a factory function for safety
# -s EXPORT_NAME: The name of that factory function
target_link_options(icer_wasm PRIVATE
        "-sWASM=1"
        "-sALLOW_MEMORY_GROWTH=1"
        "-sEXPORTED_FUNCTIONS=['_icer_lib_init', '_get_image_dimensions','_decompress_image','_malloc','_free']"
        "-sEXPORTED_RUNTIME_METHODS=['ccall','cwrap','getValue','setValue','HEAPU8','HEAPU16']"
        "-sMODULARIZE=1"
        "-sEXPORT_NAME='createIcerModule'"
        # Optional: Useful for debugging WASM in browser devtools
        # "-g"
)
