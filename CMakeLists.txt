# 最小限必要なCMakeのバージョンを指定
cmake_minimum_required(VERSION 3.10)

# プロジェクト名とバージョンを設定
project(OneWeekendRaytracing VERSION 1.0 LANGUAGES CXX CUDA)

# C++標準の指定
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

#ソースディレクトリの設定
set(SOURCES
    main.cu
)
# インクルードディレクトリの設定
include_directories(${PROJECT_SOURCE_DIR})

# 実行ファイルの作成
add_executable(OneWeekendRaytracing ${SOURCES})

#出力ファイルの名前を設定
set_target_properties(OneWeekendRaytracing PROPERTIES OUTPUT_NAME "OneWeekendRaytracing")

#実行ファイルの出力先
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/bin)

set_target_properties(OneWeekendRaytracing PROPERTIES CUDA_ARCHITECTURES "native")

find_package(CUDA REQUIRED) 

target_link_libraries(OneWeekendRaytracing PRIVATE ${CUDA_LIBRARIES})