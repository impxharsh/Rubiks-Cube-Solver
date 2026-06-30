cmake_minimum_required(VERSION 4.2)
project(RubiksCubeSolver)

set(CMAKE_CXX_STANDARD 20)

add_executable(RubiksCubeSolver main.cpp
        Model/Cube1dArray.cpp
        Model/Cube3dArray.cpp
        Model/CubeBitBoard.cpp
        Model/GenericCube.cpp
        Solver/BFSSolver.h
        Model/GenericCube.h
        Model/PatternDB/PatternDatabase.h
        Solver/DFSSolver.h
        Solver/IDAstarSolver.h
        Solver/IDDFSSolver.h
        PatternDatabases/CornerDBMaker.cpp
        PatternDatabases/CornerDBMaker.h
        PatternDatabases/CornerPatternDatabase.cpp
        PatternDatabases/CornerPatternDatabase.h
        PatternDatabases/Math.cpp
        PatternDatabases/Math.h
        PatternDatabases/NibbleArray.cpp
        PatternDatabases/NibbleArray.h
        PatternDatabases/PatternDatabase.cpp
        PatternDatabases/PatternDatabase.h
        PatternDatabases/PermutationIndexer.h
)
