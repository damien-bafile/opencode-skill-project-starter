# project-starter

opencode skill that walks through setting up a new C, C++, or Rust project.

## What it does

When you start a new project in opencode, the model will ask you about each of these (only if the relevant files don't already exist):

1. **CMake** (C/C++) — Creates CMakeLists.txt with `src/`, `include/`, `tests/`
2. **Dependencies** — Asks what libraries (C/C++) or crates (Rust) to add
3. **Justfile** — Generates a `justfile` with build/clean/test/lint/run recipes
4. **README.md** — Skeleton readme with the project name
5. **.gitignore** — Language-appropriate gitignore
6. **Formatter config** — `.clang-format` (C/C++) or `rustfmt.toml` (Rust)
7. **License** — MIT, GPL-3, Apache-2, etc.
8. **Git repo** — `git init`
9. **GitHub** — `gh repo create` (asks public or private) and push

## Install

1. Clone or copy `skills/project-starter/` into your opencode skills directory:
   ```
   mkdir -p ~/.config/opencode/skills
   cp -r skills/project-starter ~/.config/opencode/skills/
   ```

2. Add the skills path to `~/.config/opencode/opencode.jsonc`:
   ```json
   {
     "skills": {
       "paths": ["~/.config/opencode/skills"]
     }
   }
   ```

3. Restart opencode.
