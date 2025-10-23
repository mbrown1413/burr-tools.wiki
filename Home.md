
## Upstream contributions

A list of all commits in the master branch with notes about their contribution upstream.

| Commit  | Commit Message                                     | Upstream Contribution
| ------- | -------------------------------------------------- | ---------------------
| 0368c25 | Add missing include                                | Timing PR
| 6db62d4 | Add config option for rapid 3D editing             | [PR #25](https://github.com/burr-tools/burr-tools/pull/25)
| d52f310 | Increase solve timer precision                     | Timing PR
| 2314790 | Disable edits while solving to prevent segfaults   | Standalone PR
| fd6446f | Fix thread safety issues with undo/redo            | Undo PR
| ff94527 | Message on undo/redo about what was undone/redone  | Undo PR
| afba80b | Disable undo/redo menu items when cannot undo/redo | Undo PR
| 0e3d5a5 | Undo fixes and avoid clearing selections on undo   | Undo PR
| d75485d | Fix keyboard shortcuts on the "Puzzle" tab         | Undo PR
| faa8403 | Initial undo / redo functionality                  | Undo PR
| b087b56 | Fix dangling pointer error                         | :heavy_check_mark:  [PR #26](https://github.com/burr-tools/burr-tools/pull/26)
| 90ea44b | Remove deprecated std::iterator                    | :heavy_check_mark: [PR #26](https://github.com/burr-tools/burr-tools/pull/26)
| 3867892 | Disable -Woverloaded-virtual error                 | :heavy_check_mark: [PR #26](https://github.com/burr-tools/burr-tools/pull/26)
| a33f843 | Update libevent-pthreads version in github action  | :heavy_check_mark: [PR #26](https://github.com/burr-tools/burr-tools/pull/26)
| 8cb9e03 | Fix automake's need for a file named "README"      | :heavy_check_mark: None: Fork-specific
| 66ef36a | Fork-specific README.md                            | :heavy_check_mark: None: Fork-specific
| 03eda8e | Remove unused assembler_1_c::piecenumber           | Assembler PR
| 001d8d8 | Prevent click event every movement in 3d view      | [PR #25](https://github.com/burr-tools/burr-tools/pull/25)
| 1ddadde | Fix typos and grammar in assembler 1 comments      | Assembler PR
| 7019d39 | Add INSTALL file to .gitignore                     | :heavy_check_mark: None: Unneeded after meson branch merged
| 27f167a | Rename some variables in assembler_1 for clarity   | Assembler PR
| 5dd8387 | burrTxt2: Check if input file exists               | burrTxt2 PR
| fd36adf | burrTxt2 arg parsing cleanup and --help option     | burrTxt2 PR
| 29c6931 | Limit solve drop/limit to be positive to fix crash | Standalone PR
| 175ba4e | More cleanup in assembler_1                        | Assembler PR
| 4182359 | Start cleanup in assembler_1                       | Assembler PR
| b5786b9 | Reduce input timeout in burrTxt2                   | burrTxt2 PR ???
| 206b700 | Add compile-time switch to use recursive assembler | Assembler PR
| dc54403 | burrTxt2 option to select all problems             | burrTxt2 PR
| 266f73e | burrTxt2 options for solution limit, output file   | burrTxt2 PR
| be40c3f | Fix newline prints in burrTxt2                     | burrTxt2 PR
| b5bd8e4 | Catch assertion errors in burTxt2 solves           | burrTxt2 PR
