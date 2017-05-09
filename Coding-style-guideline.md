### Quick links:

- [Goals of this document](#goals-of-this-document)
- [Line length](#line-length)
- [Indents and whitespaces](#indents-and-whitespaces)
    - [Long expression splitting](#long-expression-splitting)
- [Comments](#comments)
    - [Class comments](#class-comments)
    - [Code comments](#code-comments)
    - [Copyright blocks](#copyright-blocks)
- [Naming](#naming)
    - [Files and directories](#files-and-directories)
    - [Variables and macros](#variables-and-macros)
    - [Classes and namespaces](#classes-and-namespaces)
    - [Methods and functions](#methods-and-functions)
- [Design](#design)
    - [Directory structure](#directory-structure)
    - [Submodule structure](#submodule-structure)
    - [File structure](#file-structure)
    - [Class design](#class-design)
    - [Architecture approaches](#architecture-approaches)


# Goals of this document

All ideas expressed in this document are aimed to `improve readability of the codebase`. Since this topic is quite broad we are covering only the following aspects:
- code markup (comments, indents, whitespace character placement)
- naming conventions
- design approaches


# Line length

Optimal length of each line of code is **80 characters**. It is not mandatory, but is recommended both for readability and to make code editor-friendly. Some developers may use portrait orientation of their monitor or utilize multiple column layout in their editor which would make word wrapping produce suboptimal result.

Try splitting your long lines to make them more readable without any word wrapping set.


# Indents and whitespaces

Indents allow to distinguish different scopes of code as well as improve readability of long expressions.

- For indents use **only spaces** and indent **4 spaces at a time**. Set up your editor/IDE accordingly.
- There shall be **no trailing whitespace characters** at the end of each line.
- There shall be **no more than 1 empty line** between lines of code.
- All scopes *except namespaces* **shall be indented**

<details>
<summary>Example of bad code</summary>

```c++
//! BAD: next line has trailing whitespaces at the end of line
int i = std::rand();    


if (0 == i) //! BAD: 2 empty lines used for separation
{
    // ...
}

namespace unicorn
{
    namespace video //! BAD: extra indent
    {
        class Renderer; //! BAD: extra indents
    }
}
```
</details>

<details>
<summary>Example of good code</summary>

```c++
//! GOOD: no trailing whitespaces
int i = std::rand();

if (0 == i) //! GOOD: 1 empty line used for separation
{
    // ...
}

namespace unicorn
{
namespace video //! GOOD: no extra indents
{

class Renderer; //! GOOD: no extra indents

}
}
```
</details>


## Long expression splitting

- Long expressions **shall be split** into multiple lines that have **1 extra level of indentation**. Only comments are allowed to match indentation.
- If there are commas or logic operators, they shall be put **on the next line** to allow for easier diff calculations when these expressions are expanded. (*)
- Closing scopes **shall be put on their own line** (*)

(*) - may be OK where it doesn't hurt readability

<details>
<summary>Example of bad code</summary>

```c++
if (firstCheck != 42 && //! BAD: logic operator on the wrong line
    secondCheck == 42)  //! OK: closing brace is not on its own line
{
    someFunction(someArgument,
                 someOtherArgument, //! OK: commas on the wrong lines
                 yetAnotherArgument
                 ); //! BAD: matching indent
}

Window::Window(uint32_t id, int32_t width, int32_t height,  //! OK: arguments are lightly split
    const std::string& name, Monitor* pMonitor, Window* pSharedWindow) :
    m_id( id ), m_size( width, height ), m_position( 0, 0 ),
    m_name( name ), m_pMonitor( pMonitor ), m_pSharedWindow( pSharedWindow ), m_handle( nullptr ) //! BAD: initializer list is not split
{
    // ...
}
```
</details>

<details>
<summary>Example of good code</summary>

```c++
if (firstCheck != 42
    && secondCheck == 42    //! GOOD: logic operator on the right line
    )   //! OK: closing brace on its own line on extra indent level
{
    someFunction(someArgument
        , someOtherArgument
        , yetAnotherArgument    //! GOOD: commas on the right lines
    );  //! OK: closing brace on its own line and on original indent level
}

Window::Window(uint32_t id, int32_t width, int32_t height,  //! OK: arguments are lightly split
    const std::string& name, Monitor* pMonitor, Window* pSharedWindow)
    : m_id( id )
    , m_size( width, height )
    , m_position( 0, 0 )
    , m_name( name )
    , m_pMonitor( pMonitor )
    , m_pSharedWindow( pSharedWindow )
    , m_handle( nullptr )   //! GOOD: initializer list is split, colon and commas are on the right lines
{
    // ...
}
```
</details>


# Comments

There are 3 types of comments that should be thought of:
- class comments describing classes, their methods and variables
- code comments describing complex algorithms and nonintuitive pieces of code
- copyright comment blocks

When writing Doxygen comments use `//!` for single line comments and `/** ... */` for multiline comment blocks. Try matching asterisk characters in multiline comment blocks as follows:

<details>
<summary>Example code</summary>

```c++
/** @brief  Brief description
 *
 *  @param  arg0    first argument
 *  @param  arg1    second argument
 */
```
</details>

When writing general comments use `//` for single line comments and `/* ... */` for multiline comment blocks. Matching indent is optional. Remember that main idea is improving code readability so if something is not hard to do and results in easier-to-read code - **do it**.


## Class comments

To produce documentation we use [Doxygen](https://www.stack.nl/~dimitri/doxygen/) and all files in header directories are used as input for it.

Class comments should utilize [Doxygen commands](https://www.stack.nl/~dimitri/doxygen/manual/commands.html) in `@-format`. When writing Doxygen comments keep it mind that they are used by Doxygen and developers alike so readability is a pretty big factor.

To improve readability of Doxygen comment blocks use _empty lines to separate blocks_ and _indent to align/markup information_ (mind the indent columns, try not to indent manually). Notice that in the following example there are consecutive whitespace characters after special Doxygen commands, this is done intentionally for markup purposes.

<details>
<summary>Example code</summary>

```c++
/** @brief  Does magical things
 *
 *  Magical things include but are not limited to:
 *  - cure diseases
 *  - mend wounds
 *  - create rainbow
 *
 *  @attention  Use this method at your own risk
 *
 *  @note   Magical things are of unknown nature and may not be available
 *          in all regions/environments
 *
 *  @param  seed            random seed for magical things
 *  @param  onlyPositive    flag describing if only positive powers shall be
 *                          applied
 *
 *  @return @c true on success, @c false otherwise
 */
bool UnicornPower(uint64_t seed, bool onlyPositive);

//! Window title name
std::string m_name;

//! Pointer to a monitor associated with the window
Monitor* m_pMonitor;
```
</details>


## Code comments

Even though the general rule is `code should be self-explanatory` sometimes you should add comments inside your code to guarantee readability (because of complex algorithms or nonintuitive pieces of code).

It is recommended to match preprocessor `#endif` with a comment describing what the preprocessor check was about.

It is recommended to match `namespace` closing brace with a comment containing namespace's name.

<details>
<summary>Example code</summary>

```c++
#ifdef UnicornEngine_EXPORTS
#define UNICORN_EXPORT __declspec(dllexport)
#else
#define UNICORN_EXPORT __declspec(dllimport)
#endif  // UnicornEngine_EXPORTS

namespace unicorn
{
// ...
} // unicorn
```
</details>


## Copyright blocks

Each source file should start with appropriate copyright information. For our code (not third party) the following snippet should be used:

- C++

```c++
/*
* Copyright (C) 2017 by Godlike
* This code is licensed under the MIT license (MIT)
* (http://opensource.org/licenses/MIT)
*/
```

- CMake

```cmake
# Copyright (C) 2017 by Godlike
# This code is licensed under the MIT license (MIT)
# (http://opensource.org/licenses/MIT)
```


# Naming

Consistent naming helps with code readability in a direct way.

Names **shall be short and descriptive** and, as most of other stuff, **self-explanatory**.


## Files and directories

We will only mention _naming_ conventions here, the directory layout will be covered later.

- Filenames **shall be in `UpperCamelCase`**
- Directory names **shall be in `lower_case_with_underscores`**
- Ideally directory names **shall consist only of one word**
- Header files **shall have .hpp extension**
- Source files **shall have .cpp extension**
- Template implementation files **shall have .imp extension**


## Variables and macros

- Variables **shall be in `lowerCamelCase`**
- If variable contains abbreviations, they **should follow `lowerCamelCase`** rule
- Variables **shall not contain underscores unless the underscore is a part of prefix**
    - Public class variables **shall not be prefixed**
        - If public variable is used as a proxy to some other class' functionality, it **can use [Method's naming conventions](#methods-and-functions)** instead of variable naming conventions
        - If public variable is a pointer, it **shall use pointer's prefix**
    - Protected and private class variables **shall be prefixed with `m_`**
    - Static class variables **shall be prefixed with `s_`**
    - Global static variables **shall be prefixed with `g_`**
    - Pointer variables **shall be prefixed with `p`** in addition to any other prefixes they may have
    - Variables **shall not contain any other prefixes** (i.e. Hungarian notation)
- Macros **shall be in `UPPER_CASE_WITH_UNDERSCORES`**
- CMake variables **shall be in `UPPER_CASE_WITH_UNDERSCORES`

<details>
<summary>Example code</summary>

```c++
#define Stringify(x)    #x                      //! BAD: UpperCamelCase
#define UNICORN_EXPORT __declspec(dllexport)    //! GOOD

int i;              //! OK: general name for a counter
bool g_running;     //! OK: global flag that may be accessed from other files
float f;            //! BAD: undescriptive name
float cameraFOV;    //! BAD: uppercase abbreviation

class XmlParser     //! GOOD: abbreviation
{
public:
    // ...
    
    EmptyCallback OnDone;   //! GOOD: public proxy to some callback
    
private:
    static bool s_rdy;  //! BAD: unnecessary shortening
    
    bool valid;         //! BAD: no prefix
    
    void* m_buffer;     //! OK: no pointer prefix, but OK since it's a general name
    uint32_t m_sz;      //! OK: but m_size would be better
    
    Content* m_ptr;     //! BAD: not descriptive name
    File* m_pFile;      //! GOOD
    
    multimap<string, Node*> m_stringNodeMap;    //! BAD: too descriptive
                                                //!      m_nodes would've been better
};
```
</details>


## Classes and namespaces

We will only mention _naming_ conventions here, the namespace nesting and class design will be covered later.

- Class names **shall contain a noun**
- Class names **shall be in `UpperCamelCase`**
- Namespaces **shall be in `lower_case_with_underscores`**
- Ideally namespaces **shall consist only of one word**

<details>
<summary>Example code</summary>

```c++
namespace Parsers   //! BAD: UpperCamelCase
{
namespace markup_language   //! OK: but maybe unnecessary ¯\_(ツ)_/¯
{

class Check;        //! BAD: verb instead of a noun, not descriptive
class Validator;    //! GOOD

}
}
```
</details>


## Methods and functions

To make it easier to understand what are you refering to we suggest to distinguish between methods and functions as follows:
- Function is independent and does not rely on external variables when operating on its inputs
- Method is a function that is related to a class. Static methods are still considered methods if they work with static class variables.

Naming conventions:
- Method and function names **shall contain a verb**
- Method and function names **shall be in `UpperCamelCase`**

<details>
<summary>Example code</summary>

```c++
void ProcessFromMemory(void* buffer, uint32_t size);    //! GOOD: UpperCamelCase
bool isValid() const;   //! BAD: lowerCamelCase
bool IsEof() const;     //! GOOD: UpperCamelCase and abbreviation
                        //!       IsEOF() would've been OK since it's a widely used term
```
</details>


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

Each file shall have corresponding [copyright block](#copyright-blocks) in the beginning. It will not be mentioned in the following sections.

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
