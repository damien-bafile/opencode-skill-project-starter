---
name: project-starter
description: Use when working on a new project, initializing project setup, when a project doesn't have a justfile, or when setting up version control. Triggers on project initialization, build system configuration, git setup, or discussing project tooling.
---

When working in a new project directory, go through each step below **only if the relevant files don't already exist**. Ask the user before doing anything.

Template the project name from the directory name.

1. **CMake (C/C++ only)** — If C or C++ and no `CMakeLists.txt` exists, ask if they want one with a sensible structure:
   ```
   CMakeLists.txt
   src/
   include/
   tests/
   ```

2. **Dependencies** — Ask about packages:
   - **C/C++**: "What libraries do you need?"
   - **Rust**: "What dependencies should I add?" (then `cargo add`)
   Add whatever they specify.

3. **Justfile** — If no `justfile` exists, ask if they'd like one. If yes, detect language and generate with `default` recipe (`@just --list`). Recipes:
   - **C/C++**: `build`, `clean`, `test`, `run` (wrap CMake)
   - **Rust**: `build` (cargo), `clean`, `test`, `lint` (clippy), `run`

4. **README.md** — Ask if they want a skeleton README with the project name.

5. **.gitignore** — Ask if they want one. Generate language-appropriate content (C/C++: `build/`, `*.o`, `*.a`, etc. | Rust: `target/`, `Cargo.lock` for libs).

6. **Formatter config** — Ask if they want one:
   - **C/C++**: `.clang-format` with sensible defaults
   - **Rust**: `rustfmt.toml` with their preferences (or skip since defaults are fine)

7. **License** — Ask if they want one (MIT, GPL-3, Apache-2, etc.).

8. **Git repo** — If no `.git` exists, ask. If yes, `git init`.

9. **GitHub** — After git init, ask if they want a GitHub repo created. If yes, ask **public or private**, then `gh repo create --<visibility>` and push.
