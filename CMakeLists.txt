# 必要なCMakeの最低バージョンを指定
cmake_minimum_required(VERSION 3.22)

# プロジェクト名と使用言語(CXX = C++)を宣言
project(CppHello LANGUAGES CXX)

# C++17を使用する
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)  # 指定バージョンが使えない環境ではエラーにする

# src/main.cpp から hello という実行ファイルを作成
add_executable(hello src/main.cpp)
