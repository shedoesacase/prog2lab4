cmake_minimum_required(VERSION 3.10.0)
project(MusicCD VERSION 0.1.0 LANGUAGES C CXX)

include_directories("G:/ucheba/4sem/lab4")

set(SRC
    AbstractMusic.cpp AbstractMusic.hpp
    RepositoryPrinter.cpp RepositoryPrinter.hpp
    TrackFactory.cpp TrackFactory.hpp
    TrackRepository.cpp TrackRepository.hpp
    AudioFile.cpp AudioFile.hpp
    Track.cpp Track.hpp
    IMusicFactory.hpp
)

add_library(MusicCD SHARED ${SRC})

target_link_libraries(MusicCD "G:/ucheba/4sem/lab4/libmusic.dll.a")