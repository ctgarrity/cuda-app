# cuda-app

A minimal CUDA C++ project stub. Clone or copy this repo as a starting point for new CUDA projects — the boilerplate (CMake, clangd config, `.gitignore`) is already wired up.

## What's included

| File | Purpose |
|---|---|
| `CMakeLists.txt` | CMake build — C++17/CUDA 17, native GPU arch, `cudart` |
| `.clangd` | clangd config that strips nvcc-specific flags so IDE autocomplete works |
| `src/main.cu` | Stub kernel + main — replace with your own code |
| `include/` | Header directory — add `.cuh`/`.h` files here |

## Prerequisites

- CMake 3.24+
- CUDA Toolkit (tested with 13.x)
- A clangd-based editor for IDE support (optional)

## Build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/cuda_app
```

## IDE setup (clangd)

Symlink the compilation database to the project root so clangd finds it:

```bash
ln -sf build/compile_commands.json compile_commands.json
```

## Starting a new project from this stub

```bash
# 1. Clone into your project name
git clone https://github.com/ctgarrity/cuda-app.git my-project
cd my-project

# 2. Drop the stub's git history and start fresh
rm -rf .git
git init && git add -A && git commit -m "Initial commit"

# 3. Rename the CMake project (controls the binary name)
sed -i 's/cuda_app/my-project/g' CMakeLists.txt

# 4. Point to your own remote
git remote add origin <your-repo-url>
git push -u origin main
```

Step 3 only needs to touch `CMakeLists.txt` — everything else uses `${PROJECT_NAME}` automatically, so no other files reference the name.

## Adapting for a real project

1. Replace `src/main.cu` with your entry point
2. Add source files under `src/` — they're picked up automatically via `GLOB_RECURSE`
3. Add headers under `include/`
4. Re-run `cmake -S . -B build` after adding new files (GLOB doesn't auto-refresh)
