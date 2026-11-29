## Table of contents
1. [Quick notes](#quick-notes)
2. [Features](#features)
3. [How to use](#how-to-use)
4. [Continuous integration (CI)](#continuous-integration-ci)
5. [Publishing a release](#publishing-a-release)
6. [Project structure](#project-structure)
7. [Code formatter](#code-formatter)
8. [Development Guideline](#development-guideline-can-be-found-in-the-corespond-project-here-though-it-is-not-well-organized-please-create-issues-to-help-us-know-how-to-improve)


## Quick notes
- Hello you shouldnt vibe code this thing yea? you can ask AI but, be resonsible foryour code 🥀
- Well this thing still super new and definitely not well organized yet, so we are accepting any changes to improve this project
- Fix, replace anything that you think it will make this code better!
- Defenitely remember to make it a new commit or branch
- if you are one of the project's contributors, please dont `git push --force`, only do it if you know exactly what is happening like you want to reset the remote head back to a few commits.

## Features
(not yet, the project currently under highly development)
## How to use
**Pre-built binary**

Download `lib-manager-linux-x86_64.tar.gz` and its matching `.sha256` file
from [GitHub Releases](https://github.com/TraiNguyenVan/Lib-Manager-Cpp/releases).
The binary is built for Ubuntu 24.04 on x86-64. On Windows, you can use an
Ubuntu 24.04 x86-64 WSL distribution.

```sh
sha256sum --check lib-manager-linux-x86_64.tar.gz.sha256
tar -xzf lib-manager-linux-x86_64.tar.gz
cd lib-manager-linux-x86_64
./lib_manager
```

Run the executable from the extracted directory so it can find the included
`data/` directory. The current program runs date and student-data demos.

**Build from source:**
make sure you have cmake, gcc with c++ 17 supported installed, recommend to run this on wsl, linux or mac, i havent tried Windows yet so if anyone can guarantee this works fine on windows and depends on some specific dependencies then please update this readme.
```sh
make run       # build (incremental) + run
make build     # build only
make test      # run the CTest checks (no third-party test dependency)
make fresh     # full clean rebuild
make clean     # just remove build/
```

## Continuous integration (CI)

GitHub Actions runs `make test` on pull requests targeting `main` and on
pushes to `main`. This builds the C++ app and runs the same regression tests
you can run locally. On a pull request, open **Checks** to see test failures
and their output.

## Publishing a release

In GitHub, open **Actions → Binary release → Run workflow**, select `main`,
and enter a new version tag. The workflow creates the tag after the package
passes its tests.

You can also create and push a tag from an up-to-date checkout of `main`.

```sh
git switch main
git pull --ff-only
git tag -a v0.1.0 -m "Release v0.1.0"
git push origin v0.1.0
```

Use a fresh tag each time. A tag such as `v0.1.0-alpha.1` publishes a prerelease.
The **Binary release** workflow builds and runs CTest in Release mode, tests
the extracted archive, and publishes the archive and SHA-256 checksum to
GitHub Releases. Pull requests that change the workflow or build inputs run
the packaging checks and make the test archive available under **Artifacts**
on the workflow run.

## Project structure 
```
Lib-Manager-Cpp/
├── CMakeLists.txt          # Build configuration
├── Makefile                # Convenience commands (run, build, fresh, clean)
├── main.cpp                # Entry point
├── lib plan.txt            # Planning notes
├── .gitignore
├── .clang-format
├── data/                   # data for the program to load from/save to
│   ├── books-data.txt.example
│   └── student-data.txt.example
│
├── include/                # Public headers
│   ├── book.hpp
│   ├── date.hpp
│   ├── library.hpp
│   ├── student.hpp
│   └── transaction.hpp
│
└── src/                    # Implementation
    ├── book.cpp
    ├── date.cpp
    ├── library.cpp
    ├── student.cpp
    └── transaction.cpp
```
The checked-in student file is a fictional example. Use invented names and
IDs in any public samples or tests.

## Code formatter
### This project will use clang-format as its default code formatter which you **have** to adopt to produce consistent code. The formatter can be installed by the following methods(proably more methods but your job is just to make it work so i dont bother what method do you use that much):

### If your are using Visual Studio Code family editor, you may need to install and use this extension below:

**Installation**

```https://marketplace.visualstudio.com/items?itemName=xaver.clang-format``` **or** type ctrl + shift + p and put this: ```ext install xaver.clang-**format```

**Usage**
1. First set your default formatter to clang-format by: ```Right click on you C++ code > Format Documment With > Configure Default Formatter > Clang-format```
2. Format your code by pressing ```Ctrl + Shift + I```

### If you are not using Visual Studio Code, and lets say you are using linux in general, you must install the following package and run the format command to activate the formatter on your code:

**Installation**

Linux:
- Ubuntu/Debian: ```sudo apt install clang-format```
- Fedora/RHEL: ```sudo dnf install clang-format```

MacOS:
- ```brew install clang-format```

Windows:
- i am genuiely dont know:), [PR](https://github.com/TraiNguyenVan/Lib-Manager-Cpp/pulls) to add the instruction for Windows, push straight if you are project's contributor

**Usage**

Run the following command to format your code:

```clang-format -i <filename>```

### For more info about this section check [this issue](https://github.com/TraiNguyenVan/Lib-Manager-Cpp/issues/22)
---
#### Development Guideline can be found in the corespond project [here](https://github.com/users/TraiNguyenVan/projects/2/views/2) (though it is not well organized, please create issues to help us know how to improve)