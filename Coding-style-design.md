### Quick links:

- [Directory structure](#directory-structure)
- [Submodule structure](#submodule-structure)
- [File structure](#file-structure)
- [Class design](#class-design)
- [Architecture approaches](#architecture-approaches)


# Design

The design topic is quite broad, so we'll outline the topics we'll be talking about:
- Directory structure
- File structure
- Submodule structure
- Class design
- Architecture approaches


## Directory structure

Outer structure of repository is as follows:
```console
.
├── cmake           # global cmake modules including but not limited to
│                   # UnicornEngine's cmake configuration
│
├── demos           # unicorn engine demos
├── hooks           # repository hooks
├── tests           # tests
└── UnicornEngine   # engine directory
    ├── cmake               # cmake modules describing `external` contents
    │                       # and `modules` in this directory
    │
    ├── data                # built-in shaders and other assets
    ├── docs                # doxygen settings
    ├── external            # third-party or external projects that are statically
    │                       # linked with UnicornEngine
    │
    └─ [module structure]   # typical module structure that we'll cover further
```


## Submodule structure

Each module (including UnicornEngine itself) has the following structure:
```console
[module root]
├── CMakeLists.txt      # cmake project configuration for this module
├── cmake               # [optional] cmake modules describing `modules` in this directory
├── include             # directory to be used in cmake's `include_directories()`
│   └── unicorn
│       └─ [path to module root]
│           └─ [module contents]
├── source
│   └─ [module contents]
└─ [submodules]
```

Ideally modules **shall not contain any submodules or external projects** _with obvious exception for UnicornEngine that contains those_.

All information regarding the module **shall be contained in `.cmake` file inside the `cmake` directory of parent directory**. This `.cmake` shall declare the following variables:
- `${UNICORN_ENGINE_[MODULE]_DIR}` with the path to `module root` for cmake's `add_subdirectory()`
- `${UNICORN_ENGINE_[MODULE]_INCLUDE_DIR}` with the path to `include` directory for cmake's `include_directories()`
- `${UNICORN_ENGINE_[MODULE]_LIB}` with the module's library name(s) for cmake's `add_library()` and `target_link_libraries()`
- All necessary information and prerequisites for module's `CMakeLists.txt`

External module configuration **shall be contained in `[Module]Config.cmake` file. Module name in this case shall be in `UpperCamelCase`.

Internal module configuration **shall be contained in `[module].cmake` file. Module name in this case shall be in `lower_case_with_underscores`.

<details>
<summary>Example of creating a module named `utility` with a `Logger` class</summary>

Directory structure would look like this:
```console
.
├── cmake
│   └─M UnicornEngineConfig.cmake
├── demos
├── hooks
├── tests
└── UnicornEngine
    ├─M CMakeLists.txt
    ├── cmake
    │   └─+ utility.cmake
    ├── data
    ├── docs
    ├── external
    └─+ utility
        ├─+ CMakeLists.txt
        ├─+ include
        │   └─+ unicorn             # for `#include <unicorn/...>` includes
        │       └─+ utility             # module name
        │           └─+ Logger.hpp          # headers
        └─+ source
            └─+ Logger.cpp          # sources without module hierarchy

```

Now let's cover all modified/added files one by one:
- `M cmake/UnicornEngineConfig.cmake`
```diff
@@ -14,4 +14,5 @@ set(UNICORN_ENGINE_INCLUDE_DIR

 set(UNICORN_ENGINE_INCLUDE_DIRS
     "${UNICORN_ENGINE_INCLUDE_DIR}"
+    "${UNICORN_ENGINE_ROOT}/utility/include"
     CACHE LIST "List of UnicornEngine include directories")
```

- `M UnicornEngine/CMakeLists.txt`
```diff
@@ -46,3 +46,6 @@ include(loguru)
 ## STB
 include(stb)
+
+## utility
+include(utility)

@@ -76,5 +79,6 @@ if (BUILD_SHARED_LIBS)
     add_definitions(-D${UNICORN_ENGINE_LIB}_EXPORTS)
 endif()

+add_subdirectory(utility)

 set(UNICORN_ENGINE_HEADERS
@@ -113,6 +117,8 @@ set(UNICORN_ENGINE_SOURCES
 add_library(${UNICORN_ENGINE_LIB}
     ${UNICORN_ENGINE_HEADERS}
     ${UNICORN_ENGINE_SOURCES}
+
+    $<TARGET_OBJECTS:${UNICORN_ENGINE_UTILITY_LIB}>
 )

 if ("${CMAKE_CXX_COMPILER_ID}" STREQUAL "GNU")
```

- `A UnicornEngine/cmake/utility.cmake`
```cmake
# Copyright (C) 2017 by Godlike
# This code is licensed under the MIT license (MIT)
# (http://opensource.org/licenses/MIT)

set(UNICORN_ENGINE_UTILITY_DIR
    "${UNICORN_ENGINE_ROOT}/utility"
)

set(UNICORN_ENGINE_UTILITY_LIB
    utility
)
```

- `A UnicornEngine/utility/CMakeLists.txt`
```cmake
# Copyright (C) 2017 by Godlike
# This code is licensed under the MIT license (MIT)
# (http://opensource.org/licenses/MIT)

cmake_minimum_required(VERSION 3.0)
cmake_policy(VERSION 3.0)

set(UTILITY_HEADERS
    include/unicorn/utility/Logger.hpp
)

set(UTILITY_SOURCES
    source/Logger.cpp
)

add_library(${UNICORN_ENGINE_UTILITY_LIB} OBJECT
    ${UTILITY_HEADERS}
    ${UTILITY_SOURCES}
)

if (UNIX)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fPIC")
endif()
```

There are also `Logger.hpp` and `Logger.cpp` files that we will not list here since they're not adding anything to the example.
</details>

---

Here is the outline of this design approach (points marked with **†** are subject to change):
- The idea is to separate _all external information_ (that can be used from different CMake files throughout the project i.e. tests, libraries, etc) from _internal mechanisms_ performed by module's `CMakeLists.txt`.
- Only _domains_ are described as modules. Not every directory is a CMake project.
- If you're not sure where your files shall be located, please ask for help in our [Discord chat](https://discord.gg/kQVvHQg)
- `cmake/UnicornEngineConfig.cmake`
    - **†** File contains hardcoded values that do not rely on `module.cmake`. This is done so that external projects (i.e. games) can use the same CMake variable for `include_directories()` to resolve all `#include <unicorn/...>` directives. _Note: [#65](https://github.com/Godlike/Unicorn/issues/65) is addressing this point._
- `UnicornEngine/CMakeLists.txt`
    - The `include([module])` and `add_subdirectory(${UNICORN_ENGINE_[MODULE]_DIR})` are split in order to allow for some global flags to be entered in-between.
- `UnicornEngine/cmake/[module].cmake`
    - Declares needed variables for proper CMake processing (both for `UnicornEngine/CMakeLists.txt` and `UnicornEngine/[module]/CMakeLists.txt`)
- `UnicornEngine/[module]/include`
    - **Contains the whole tree of includes starting with `unicorn` at top level**. This is done to allow `#include <unicorn/...>` directives without the use of final compiled package of includes (after cmake's `install()`.
- `UnicornEngine/[module]/source`
    - **Does not contain the whole tree, only the infrastructure of the module**. The directory should still follow the same structure as the `include/unicorn/[module path]` directory.

---

On a different note we have to address what should be used as a `git submodule` and not placed inside the repository. Here is a quick list of questions that you can use for a reference:
- Is the module developed solely for our project? If not - it should always be used as `git submodule`.
- Will commits for the module unnecessarily clutter `master` commit history and pull requests?
- Will the use of the module benefit of `revert` feature? If commit history is rich, it would be easier to rollback to some previous state by switching `git submodule hash` instead of reverting commits.
- Shall the project use only **stable** versions of the module?
- Are the issues for the module independent from the project?
- Does it make sense to provide third-party solutions for the same _domain of problems_ as an alternative to this module? i.e. support of different physics engines

## File structure

In this section we will discuss different file structures:
- [CMake module structure](#cmake-module-structure)
- [CMakeLists.txt structure](#cmakeliststxt-structure)
- [Header structure](#header-structure)
- [Source structure](#source-structure)

Each file shall have corresponding [copyright block](Coding-style-guideline#copyright-blocks) in the beginning. It will not be mentioned in the following sections.

### CMake module structure

All variables in CMake module files (`.cmake`) **shall have descriptive docstring**.

External module configuration shall be structured as follows:
1. Module configuration variables that will be processed by module's CMakeLists.txt [if applicable]
2. `${[MODULE]_DIR}` and `${[MODULE]_INCLUDE_DIR}` variables
3. `${[MODULE]_LIB}` variable [if applicable]

Internal module configuration shall be structured as follows:
1. `${[MODULE]_DIR}` and `${[MODULE]_INCLUDE_DIR}` variables
2. `${[MODULE]_LIB}` variable [if applicable]
3. Validations and other variables for the module
    - May include `add_definitions()` if necessary

### CMakeLists.txt structure

Try to keep the following structure for CMakeLists.txt files:
1. `cmake_minimum_required()` and `cmake_policy()`
    - Try to keep the minimum required version. Check with documentation when in doubt
2. `include_directories()`
3. `add_definitions()`
4. `set([MODULE]_HEADERS)` containing all headers in this module
    - Use empty lines to separate directories
    - Consider splitting to several variables if the list gets too long
5. `set([MODULE]_SOURCES)` containins all sources in this module
    - Use empty lines to separate directories
    - Consider splitting to several variables if the list gets too long
6. `add_library(${[MODULE}_LIB OBJECT)` with all `${[MODULE]_HEADERS}` and `${[MODULE]_SOURCES}`

This list shall be used as a guide and not the rule. If it makes sense to reorder some stuff for better readability - go for it.

### Header structure

1. The `#define` guard
    - All header files should have `#define` guards to prevent multiple inclusion
    - The name of the guard should be formatted according to file's include path:
    ```c++
    #ifndef UNICORN_SYSTEM_LOGGER_HPP
    #define UNICORN_SYSTEM_LOGGER_HPP

    // ...

    #endif  // UNICORN_SYSTEM_LOGGER_HPP
    ```
2. Include directives in the following order:
    1. Other headers in this module
    2. Headers from other `unicorn` modules
    3. Headers from third-party modules but **only if they should be included from header files**
    4. System includes

    ---

    - Use empty lines to separate between groups
    - Use empty lines to separate directories within their group
    - All include directives shall be sorted alphabetically within their group
3. Preprocessor macros
    - If some `#include` depends on some preprocessor definition, it may be placed next to the corresponding `#include` definition
4. Forward declarations
    - Use forward declarations **where it makes sense**
    - Avoid using forward declarations when you're _using the variable_ (even when you're just proxying it)
    - Remember about potential problems with forward declarations such as:
        - Hidden dependencies when recompilations didn't happen for the code that was _using the variable_
        - External module updates may brake forward declarations altogether
        - If a header declares multiple symbols, forward declaring them would be more verbose than a simple `#include` which may hurt readability
        - Forward declarations may be proxied from other `#include` directives, so be aware of it
5. Class/struct/template declarations
    - Access modifiers **shall be explicitly stated and declared in the following order**:
        1. `public`
        2. `protected`
        3. `private`
    - Empty access modifiers **shall be omitted**
    - Each access modifier **shall be declared only once**
    - Contents of each access modifier group **shall be in the following order**:
        1. `using`
        1. `typedef`
        1. nested `class`/`struct`/`template`
        1. `static const` variables
        1. `static` methods
        1. `static` variables
        1. class methods (with rule of five)
            1. all needed versions of constructor
            2. copy constructor
            3. copy assignment operator
            4. move constructor
            5. move assignment operator
            6. destructor
            7. all other methods
        1. class variables
6. `#include` for template implementation [if applicable]

Important notes:
- Use general language features instead of `#pragma`.
- Avoid using `#pragma` altogether when you can help it. **Pragmas are implementation dependent**. Use them only when you _know what you're doing_ and you _aim only at specific compilers_ (i.e. eliminating _false positive_ warnings).

## Class design

## Architecture approaches

