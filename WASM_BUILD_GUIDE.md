# WASM Build Guide for tree-sitter-gdscript

This guide explains how to build WebAssembly (WASM) files for the tree-sitter-gdscript grammar, enabling parsing in Node.js and browser environments.

## Overview

### What WASM Does for tree-sitter

WebAssembly allows tree-sitter grammars to run in environments where native compilation isn't possible or convenient:

- **Browser environments**: Enable syntax highlighting and code navigation in web-based editors
- **Node.js**: Run parsers without platform-specific native binaries
- **Cross-platform**: Single WASM file works on Windows, macOS, Linux, and more

### When to Use WASM vs Native

| Scenario             | Recommended Approach                   |
| -------------------- | -------------------------------------- |
| Browser applications | **WASM** (required)                    |
| Node.js applications | **Native** (faster) or WASM (portable) |
| Native applications  | **Native** libraries (.so/.dylib/.dll) |
| Development/testing  | **WASM** (playground)                  |

### Purpose for tree-sitter-gdscript

tree-sitter-gdscript provides WASM for:

1. **Playground development**: `npm start` uses WASM for interactive grammar testing
2. **npm package distribution**: Users can parse GDScript in pure JavaScript environments
3. **Editor integrations**: Web-based Godot editors (e.g., Web Godot) need WASM parsing

## Current Configuration

### What's Already Set Up

This project has complete WASM build infrastructure configured:

- ✅ Emscripten integration via tree-sitter-cli
- ✅ External scanner (src/scanner.c) configured for WASM compilation
- ✅ npm scripts for easy building
- ✅ package.json includes WASM files in distribution

### package.json Scripts

```json
{
  "scripts": {
    "prestart": "tree-sitter build --wasm",
    "start": "tree-sitter playground"
  }
}
```

The `prestart` script automatically builds WASM before launching the playground, ensuring the .wasm file is always up-to-date.

### Files Array

```json
{
  "files": [
    "grammar.js",
    "tree-sitter.json",
    "binding.gyp",
    "prebuilds/**",
    "bindings/node/*",
    "queries/*",
    "src/**",
    "*.wasm"
  ]
}
```

The `*.wasm` pattern ensures the generated WASM file is included when publishing to npm.

### tree-sitter-cli Version

```json
{
  "devDependencies": {
    "tree-sitter-cli": "^0.24.7"
  }
}
```

This version includes full WASM support via Emscripten integration.

### External Scanner (src/scanner.c)

tree-sitter-gdscript includes a complex external scanner that handles:

- **Indentation tracking**: INDENT/DEDENT tokens for Python-like syntax
- **String literals**: Multi-line strings, raw strings, named strings
- **Comment handling**: Line comments and region markers (#region/#endregion)
- **Node paths**: Special GDScript syntax for node references

The scanner is 629 lines of C code and is automatically compiled into WASM during the build process.

## Prerequisites

### Installing Emscripten SDK

Emscripten (emcc) is required to compile C code to WebAssembly. The tree-sitter CLI uses it to build the .wasm file.

#### macOS/Linux

```bash
# Clone Emscripten SDK
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk

# Install latest SDK
./emsdk install latest
./emsdk activate latest

# Source environment (add this to ~/.bashrc, ~/.zshrc, or equivalent)
source ./emsdk_env.sh

# Verify installation
emcc --version
```

Expected output:

```
emcc (Emscripten gcc/clang-like replacement + linker emulating GNU ld) 3.1.58
```

#### Windows

**Option 1: Using Git Bash or WSL**

```bash
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
emsdk install latest
emsdk activate latest
emsdk_env.bat
```

**Option 2: Using PowerShell**

```powershell
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
.\emsdk install latest
.\emsdk activate latest
.\emsdk_env.bat
```

#### Adding to Shell Profile

For permanent setup, add to your shell profile:

**Bash (~/.bashrc)**

```bash
export PATH="/path/to/emsdk:$PATH"
source /path/to/emsdk/emsdk_env.sh
```

**Zsh (~/.zshrc)**

```zsh
export PATH="/path/to/emsdk:$PATH"
source /path/to/emsdk/emsdk_env.sh
```

**Fish (~/.config/fish/config.fish)**

```fish
set -gx PATH /path/to/emsdk $PATH
source /path/to/emsdk/emsdk_env.fish
```

Replace `/path/to/emsdk` with your actual emsdk path.

### Quick Setup Verification

Run this command to verify everything is ready:

```bash
emcc --version && tree-sitter --version
```

Both commands should succeed without errors.

## Building WASM Locally

### Method 1: npm run prestart (Recommended)

Builds WASM and prepares for playground testing:

```bash
npm run prestart
```

This:

1. Validates `grammar.js`
2. Regenerates `src/parser.c` if needed
3. Compiles `src/parser.c` and `src/scanner.c` to `tree-sitter-gdscript.wasm`
4. Places the .wasm file in the project root

Then launch the playground:

```bash
npm start
```

### Method 2: Direct tree-sitter CLI Command

Build WASM directly without prestart hook:

```bash
npx tree-sitter build --wasm
```

Or globally:

```bash
tree-sitter build --wasm
```

### Method 3: Via Playground

The playground automatically uses WASM if available:

```bash
npm start
```

If `tree-sitter-gdscript.wasm` doesn't exist, tree-sitter will generate it on-the-fly (requires emcc in PATH).

### Output Files Explained

After building, you'll find:

```
tree-sitter-gdscript/
├── tree-sitter-gdscript.wasm  ← WASM file (the output)
├── src/
│   ├── parser.c               ← Generated from grammar.js
│   └── scanner.c              ← External scanner (already exists)
└── grammar.js                 ← Grammar definition
```

**Important**: The .wasm file is generated in the **project root**, not in the src/ directory.

## Understanding the Build Process

### Step-by-Step: What Happens During `tree-sitter build --wasm`

#### 1. Grammar Validation

tree-sitter validates `grammar.js` for syntax errors and undefined rules:

- Checks for rule name conflicts
- Validates token types
- Ensures all referenced rules are defined

#### 2. Parser Generation (if needed)

If `src/parser.c` doesn't exist or `grammar.js` is newer:

- Reads `grammar.js`
- Generates a state machine parser in C
- Writes to `src/parser.c`
- This file is ~2000-5000 lines of auto-generated C code

#### 3. External Scanner Compilation

The external scanner `src/scanner.c` is compiled to WASM:

- Handles tokens that can't be expressed in the grammar (INDENT, DEDENT, etc.)
- Compiled alongside the generated parser
- Automatically linked into the WASM module

#### 4. WASM Compilation

Using Emscripten (emcc), tree-sitter compiles:

- Input files: `src/parser.c`, `src/scanner.c`
- Compiler flags: Optimized for size (`-Os`), WebAssembly target
- Output: `tree-sitter-gdscript.wasm`

The compilation process:

```bash
emcc src/parser.c src/scanner.c \
  -o tree-sitter-gdscript.wasm \
  -s WASM=1 \
  -s SIDE_MODULE=1 \
  -Oz \
  -I src/
```

#### 5. Output Placement

The final `tree-sitter-gdscript.wasm` file is placed in the project root and is ready for:

- Local testing in the playground
- Distribution via npm
- Browser embedding

### What's Inside the WASM File

The .wasm file is a self-contained WebAssembly module containing:

- Parser logic (state machine)
- Scanner logic (indentation, strings, comments)
- tree-sitter runtime (glue code)
- All compiled into a single binary format (typically 50-200KB)

## Troubleshooting

### emcc not found

**Error:**

```
Error: emcc not found. Please install Emscripten: https://emscripten.org/docs/getting_started/downloads.html
```

**Solution:**

1. Install Emscripten (see Prerequisites section)
2. Source the environment: `source /path/to/emsdk/emsdk_env.sh`
3. Verify: `emcc --version`
4. Try building again: `npm run prestart`

### Permission denied on emsdk

**Error:**

```
bash: ./emsdk: Permission denied
```

**Solution:**

```bash
chmod +x emsdk/emsdk
./emsdk install latest
```

### Scanner compilation errors

**Common Issues:**

1. **Missing tree_sitter/parser.h**

   ```
   fatal error: tree_sitter/parser.h: No such file or directory
   ```

   **Solution**: Run `tree-sitter generate` first to generate header files

2. **Undefined references**

   ```
   undefined reference to `tree_sitter_gdscript_external_scanner_scan'
   ```

   **Solution**: Ensure scanner.c exports the required functions:
   - `tree_sitter_gdscript_external_scanner_create()`
   - `tree_sitter_gdscript_external_scanner_destroy()`
   - `tree_sitter_gdscript_external_scanner_scan()`
   - `tree_sitter_gdscript_external_scanner_serialize()`
   - `tree-sitter_gdscript_external_scanner_deserialize()`

3. **Compilation warnings**
   ```
   warning: unused variable 'x'
   ```
   These are usually safe to ignore, but consider fixing if they indicate real issues.

### WASM file not generated

**Checklist:**

- [ ] Emscripten is installed and emcc is in PATH
- [ ] Run `emcc --version` to verify
- [ ] Check for errors in build output
- [ ] Verify `src/parser.c` exists (run `tree-sitter generate` if not)
- [ ] Verify `src/scanner.c` exists
- [ ] Try with verbose output: `npx tree-sitter build --wasm --verbose`

If the file still isn't generated, check if there's an error message in the build output.

### Large file size

**Expected size**: `tree-sitter-gdscript.wasm` is typically 50-200KB

**If it's significantly larger (>500KB):**

- Check if you're building in debug mode (use `-Os` or `-Oz` optimization)
- Verify `src/parser.c` was regenerated properly
- Check for unnecessary dependencies in scanner.c

**Minimization tips:**

```bash
# Build with maximum optimization
emcc src/parser.c src/scanner.c \
  -o tree-sitter-gdscript.wasm \
  -s WASM=1 \
  -s SIDE_MODULE=1 \
  -Oz \
  --closure 1 \
  -I src/
```

Note: tree-sitter-cli handles most optimizations automatically.

### Additional Resources

- **Emscripten Porting Guide**: https://emscripten.org/docs/porting/index.html
- **Emscripten Troubleshooting**: https://emscripten.org/docs/compiling/Troubleshooting.html
- **tree-sitter GitHub Issues**: https://github.com/tree-sitter/tree-sitter/issues

## Using the WASM File

### Node.js Integration

**Install the package:**

```bash
npm install tree-sitter-gdscript
```

**Basic usage:**

```javascript
const Parser = require("tree-sitter");
const GDScript = require("tree-sitter-gdscript");

const parser = new Parser();
parser.setLanguage(GDScript);

const sourceCode = `
func hello():
    print("Hello, World!")
`;

const tree = parser.parse(sourceCode);
console.log(tree.rootNode.toString());

// Output:
// (source_file
//   (function_definition
//     name: (identifier)
//     parameters: (parameters)
//     body: (block
//       (expression_statement
//         (call
//           function: (identifier)
//           arguments: (argument_list (string))))))
```

**Using WASM explicitly:**

```javascript
const Parser = require("tree-sitter");
const WebAssembly = require("webassembly");

const wasmBytes = require("fs").readFileSync("tree-sitter-gdscript.wasm");

WebAssembly.instantiate(wasmBytes).then(({ instance }) => {
  const language = Parser.Language.load(instance);
  const parser = new Parser();
  parser.setLanguage(language);

  const tree = parser.parse("var x = 42");
  console.log(tree.rootNode);
});
```

### Browser Usage

**Loading via CDN:**

```html
<script src="https://unpkg.com/tree-sitter@0.20.0"></script>
<script>
  fetch("/tree-sitter-gdscript.wasm")
    .then((response) => response.arrayBuffer())
    .then((bytes) => treeSitter.Language.load(bytes))
    .then((language) => {
      const parser = new treeSitter.Parser();
      parser.setLanguage(language);

      const tree = parser.parse("func test(): pass");
      console.log(tree.rootNode.toString());
    });
</script>
```

**Using with ES modules:**

```javascript
import Parser from "web-tree-sitter";

await Parser.init();
const parser = new Parser();

const languageBytes = await fetch("tree-sitter-gdscript.wasm").then((r) =>
  r.arrayBuffer(),
);
const language = await Parser.Language.load(languageBytes);

parser.setLanguage(language);
const tree = parser.parse("var x = 10");
```

### Via npm Package

Users can simply install and use the package:

```bash
npm install tree-sitter-gdscript
```

The package includes the WASM file automatically (due to the `*.wasm` pattern in package.json `files` array).

```javascript
const GDScript = require("tree-sitter-gdscript");
// Works with both native and WASM depending on environment
```

## Development Workflow

### Typical Development Cycle

```bash
# 1. Edit grammar or scanner
vim grammar.js      # or
vim src/scanner.c

# 2. Generate parser (if grammar.js changed)
npm run generate   # or: tree-sitter generate

# 3. Test with corpus
npm test           # or: tree-sitter test

# 4. Build WASM for playground
npm run prestart   # or: tree-sitter build --wasm

# 5. Test in playground
npm start

# 6. Repeat as needed
```

### Quick Commands Reference

| Task                         | Command                |
| ---------------------------- | ---------------------- |
| Generate parser from grammar | `npm run generate`     |
| Test grammar with corpus     | `npm test`             |
| Build WASM                   | `npm run prestart`     |
| Start playground             | `npm start`            |
| Parse a file                 | `npm run parse <file>` |
| Format code                  | `npm run format`       |

### When to Rebuild WASM

**Rebuild WASM when:**

- You modify `grammar.js`
- You modify `src/scanner.c`
- You want to test changes in the playground
- You're preparing for a release

**No rebuild needed when:**

- You only edit test files
- You only edit documentation
- You only edit corpus files

## CI/CD Integration

### GitHub Actions

The project includes a GitHub Actions workflow that automatically builds WASM when you push a version tag:

**File**: `.github/workflows/build_publish.yml`

**Jobs**:

- `build_wasm`: Installs Emscripten SDK and builds `tree-sitter-gdscript.wasm`
- `build_native_binaries`: Builds native Node.js modules for multiple platforms
- `publish_npm`: Publishes to npm (depends on both WASM and native builds)

**Trigger**:

```bash
git tag -a v6.1.0
git push --tags
```

### Testing with act Locally

You can test the CI/CD pipeline locally using `act` (GitHub Actions runner):

**Install act**:

```bash
# Install from releases
# https://github.com/nektos/act/releases
```

**Run WASM build job**:

```bash
act -j build_wasm --platform ubuntu-latest=catthehacker/ubuntu:act-latest
```

**Copy artifacts from act containers**:

After running act with podman, you can extract the built WASM file:

```bash
# Find running act containers
podman ps -a | grep act

# Copy WASM file from container
podman cp <container_id>:/home/nathanael/Development/OSS/tree-sitter-gdscript/tree-sitter-gdscript.wasm .

# Verify the file
ls -lh tree-sitter-gdscript.wasm
xxd tree-sitter-gdscript.wasm | head
```

**Note**: The WASM file is in `.gitignore` and not committed to the repository. It's built fresh each time in CI/CD.

## Reference

### Emscripten Documentation

- **Main Docs**: https://emscripten.org/docs/
- **Porting Guide**: https://emscripten.org/docs/porting/index.html
- **Getting Started**: https://emscripten.org/docs/getting_started/downloads.html
- **API Reference**: https://emscripten.org/docs/api_reference/

### tree-sitter Resources

- **tree-sitter GitHub**: https://github.com/tree-sitter/tree-sitter
- **tree-sitter Documentation**: https://tree-sitter.github.io/tree-sitter/
- **Creating Grammars**: https://tree-sitter.github.io/tree-sitter/creating-parsers
- **External Scanners**: https://tree-sitter.github.io/tree-sitter/creating-parsers#external-scanners

### Helpful Tools

- **wasm-objdump**: Inspect WASM binaries (`wasm-objdump -x tree-sitter-gdscript.wasm`)
- **wasm-dis**: Disassemble WASM to text format
- **w2c**: Convert WASM to C

## Summary

Building WASM for tree-sitter-gdscript:

1. **Install Emscripten** - One-time setup with `emsdk install latest`
2. **Run `npm run prestart`** - Builds WASM automatically
3. **Test with `npm start`** - Launch playground with WASM support
4. **Distribute via npm** - The `*.wasm` pattern ensures inclusion

The external scanner in `src/scanner.c` is automatically compiled alongside the parser, handling GDScript-specific features like indentation and string literals.

For issues, see the troubleshooting section or refer to the Emscripten porting guide at https://emscripten.org/docs/porting/index.html
