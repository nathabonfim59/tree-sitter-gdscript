# tree-sitter-gdscript

GDScript grammar for [tree-sitter][].

- https://www.npmjs.com/package/tree-sitter-gdscript
- https://crates.io/crates/tree-sitter-gdscript

## Latest Godot Commit Syntactically Synced

Note: _Some commits may have been missed._

```bash
git log --oneline --no-merges modules/gdscript
```

[6ae54fd787](https://github.com/godotengine/godot/commits/6ae54fd787)

## How To

- Test grammar
  1. `npm run genTest`
- Test scanner
  1. Edit "src/scanner.c"
  1. `npm run test`, no need to generate.
- Build prebuilds
  1. `npm run genTest`
  1. `npm run prebuild`
- Build with node-gyp
  1. `npm run genTest`
  1. `npm install node-gyp`
  1. `node-gyp rebuild`
- Build WASM for web/browser use
  1. Install Emscripten:
     ```bash
     git clone https://github.com/emscripten-core/emsdk.git
     cd emsdk && ./emsdk install latest && ./emsdk activate latest
     source ./emsdk_env.sh
     ```
  2. Build WASM:
     ```bash
     npm run prestart
     ```
  3. Use in Node.js:
     ```javascript
     const Parser = require("tree-sitter");
     const GDScript = require("tree-sitter-gdscript");
     const parser = new Parser();
     parser.setLanguage(GDScript);
     ```
  4. Test in playground:
     ```bash
     npm start
     ```
  - Note: The `.wasm` file is automatically included in the npm package and can be used in browser environments via tree-sitter-wasm. See WASM_BUILD_GUIDE.md for more details.
- Edit
  1. Write tests in corpus to express behavior.
  1. Make grammar or scanner edits.
  1. See above for running tests.
  1. `npm run format`
  1. Commit changes.
     - If commit is an issue fix, prefix message with `fix #<issue-number>:`
     - List the rules changed in commit message.
     - Note what rules need to be updated in [nvim-treesitter][] queries.
  1. Commit generated files with the latest non-wip commit.
  1. Push
- Release
  1. Manually edit version in package files: CMakeLists.txt, Cargo.toml,
     Makefile, pyproject.toml, tree-sitter.json
  1. `npm version --git-tag-version false <major, minor, patch>`
  1. `git tag -a v<version>`
  1. `git push && git push --tags`
  1. `cargo package`
  1. `cargo publish`

Note: `node-gyp-build` will check for binaries in both `build` and `prebuilds`
directories.

[tree-sitter]: https://github.com/tree-sitter/tree-sitter
[nvim-treesitter]: https://github.com/nvim-treesitter/nvim-treesitter
