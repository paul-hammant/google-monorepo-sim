# Google Monorepo Simulation - Claude Context

## Project Overview
This is a simulated Google-style monorepo built by [aeb](https://github.com/aether-lang-dev/aeb), a Bazel-inspired polyglot build runner whose build files are written in Aether. It supports multiple languages (Java, Kotlin, Go, Rust, TypeScript, .NET) with dependency-aware compilation and testing.

## Build System
- **Build files**: each module has dot-prefixed `.ae` files (`.build.ae`, `.tests.ae`, `.dist.ae`, `.<name>.jar.ae`, ...). Any dot-prefixed `.ae` file is a node in the graph.
- **Runner**: `aeb <target>` (or `aeb --scan '<glob>'`) reads the `dep(...)` lines as text, topo-sorts, compiles the build files into one native orchestrator, and runs independent nodes in parallel. A bare `aeb` is an error: name a target or a scan glob.
- **SDK**: aeb's own `lib/<lang>/module.ae` (`java.javac()`, `kotlin.kotlinc()`, `go.build()`, `rust.cargo_project()`, `ts.tsc_files()`, `ts.mocha(...)`, `java.junit5()`, `java.shade()`, ...). Nothing is symlinked into this repo; aeb builds against its own `lib/`.
- **Caching**: content-addressed (aeb's `lib/cache`), not timestamps.

## Key Architecture Principles
- **Dependencies**: `dep("path/to/.build.ae")` inside `bldr.build() { ... }`. A package from an ecosystem names it: `dep("maven:g:a:v")`, `dep("npm:...")`.
- **Entrypoint**: `aeb(cap) { bldr.build() { ... } }`. A build file reaches only what it declares: to call `os`, `fs`, `io` and other std modules with ambient authority directly, name them, `aeb(cap, os) {`. Better, keep commands in an SDK.
- **Hermetic outputs**: all artifacts go to `target/` (never checked in)
- **Language-specific structures**: `{language}/components/` for libraries, `{language}/applications/` for executables
- **Test parallelism**: `{language}tests/` mirrors source structure

## Critical Build Files
- `.build.ae`: Compiles a single module and its dependencies
- `.tests.ae`: Compiles and runs tests for a module
- `.dist.ae`: Packages a module (e.g., fat jar)
- `shared-build-scripts/`: TypeScript helpers (base-tsconfig generation, npm path mapping) that aeb's TS SDK calls
- `libs/javascript/npm_vendored/`: `package.json` + `package-lock.json` + `package-map`; `node_modules/` is installed by `libs/javascript/npm_vendored/.install.ae` (`npm install`), not committed

## TypeScript Specifics
- **NO global.d.ts files**: Use targeted type declarations or npm_deps
- **NO generic include patterns**: Avoid `"include": ["*.ts"]` in tsconfig.json
- **Path mappings**: All dependencies must be explicitly mapped in generated base-tsconfig.json
- **npm packages**: depend on the package's registering node, e.g. `dep("libs/javascript/mocha/.mocha.npm.ae")` (each one calls `ts.npm_vendored("libs:javascript/<name>")` and depends on the install node)

## FFI Integration Patterns
- **ffi-napi-v22**: Available in npm_vendored, access via `require('/absolute/path/to/ffi.js')`
- **Go shared libraries**: Build to `target/components/{name}/lib/lib{name}.so`
- **Absolute paths**: Use full paths for FFI library loading to avoid module resolution issues

## Common Gotchas
1. **Module resolution**: TypeScript in this monorepo doesn't use standard Node module resolution
2. **Dependency declaration**: Declare deps in `.build.ae` for compile-time, and again in `.tests.ae` if tests need them
3. **npm packages**: Must be added to `libs/javascript/npm_vendored/package-map` to be usable
4. **Clean builds**: the cache is content-addressed; delete `target/` to force a clean build
5. **Variable naming**: Don't use `module` as a variable name in `.ae` files (Aether codegen issue)

## Workflow Tips
- Build everything: `aeb --scan '.build.ae'` (tests: `aeb --scan '.tests.ae'`)
- Clean builds: Remove `target/` directory
- Add npm deps: update `package.json` (and `package-map`) in `libs/javascript/npm_vendored/`, run `npm install` there to refresh `package-lock.json`, and add a `.<name>.npm.ae` node like the existing ones
- Check dependencies: `aeb explain <file>`, `aeb deps <file>`, `aeb rdeps <file>`
