```
Author: niosus
Branch: homework-5
Commit: 8b6b99602c0bf390f640739fb5a66388d08ac8f8
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ❌ |
| Homework 5 | Pixelator build | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ❌ |

# Encountered errors

<details><summary><b>Example homework | Copy of the example (fill me) | Ls output test</b></summary>


**`Status code`** 13

**`Input`**
```
bash commands.sh
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1 +1 @@

-
+commands.sh

```


--------

</details>


<details><summary><b>Homework 5 | Pixelator build | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/pixelator_debe9ea689e31f73b31a566e297ef6e5/validation_tests/drawer_test.cpp:1:10: fatal error: pixelator/drawer.hpp: No such file or directory
    1 | #include "pixelator/drawer.hpp"
      |          ^~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:76: validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1255: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- ┌─ FTXUI options ─────────────────────
-- │ FTXUI_ENABLE_INSTALL     : ON
-- │ FTXUI_BUILD_EXAMPLES     : OFF
-- │ FTXUI_QUIET              : OFF
-- │ FTXUI_BUILD_DOCS         : OFF
-- │ FTXUI_BUILD_TESTS        : OFF
-- │ FTXUI_BUILD_TESTS_FUZZER : OFF
-- │ FTXUI_ENABLE_COVERAGE    : OFF
-- │ FTXUI_DEV_WARNINGS       : OFF
-- │ FTXUI_CLANG_TIDY         : OFF
-- └─────────────────────────────────────
-- Configuring done (0.2s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/homework_checker/pixelator_debe9ea689e31f73b31a566e297ef6e5/build
[  2%] Built target gtest
[ 10%] Built target screen
[ 12%] Built target use_stb_image
[ 14%] Built target gmock
[ 17%] Built target gtest_main
[ 19%] Built target use_ftxui
[ 20%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o
[ 65%] Built target dom

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
