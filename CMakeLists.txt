cmake_minimum_required(VERSION 3.10...3.28)

project(PrimeChecker LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include_directories(include)

# 메인 실행파일
add_executable(PrimeChecker
    src/main.cpp
    src/PrimeChecker.cpp
)

# GoogleTest 포함
add_subdirectory(googletest-1.16.0)

# 테스트 실행파일
add_executable(PrimeCheckerTest
    test/PrimeCheckerTest.cpp
    src/PrimeChecker.cpp
)

target_link_libraries(PrimeCheckerTest
    gtest_main
)

target_include_directories(PrimeCheckerTest PRIVATE include)

enable_testing()
add_test(NAME PrimeCheckerTest COMMAND PrimeCheckerTest)