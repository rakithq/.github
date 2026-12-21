<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../brand/rakit/rakit-wordmark-dark.svg">
  <img alt="Rakit" src="../brand/rakit/rakit-wordmark-light.svg" height="120">
</picture>

Rakit is a family of C++ libraries for game engines. Each library does one
job well and you can use it alone:

- **[Rakit UI](https://github.com/rakithq/rakit-ui)**: game UI with HTML and
  CSS, for native game engines. The latest release is
  [0.2.0](https://github.com/rakithq/rakit-ui/releases/tag/v0.2.0).
  Milestone 1 (a main menu and a settings screen) is done.
- **[Rakit Audio](https://github.com/rakithq/rakit-audio)**: a mixer and
  data-driven sound events, for native game engines. The latest release is
  [0.1.0](https://github.com/rakithq/rakit-audio/releases/tag/v0.1.0).
  Milestone 1 (a sound test room) is done.
- Libraries for rendering and more are planned.

Each library starts from the
[Rakit library template](https://github.com/rakithq/rakit-template), which
gives the shared build, CI and C API rules.

All libraries:

- Are written in C++23 and give a stable C API, so you can use them from C,
  C++ and other languages.
- Build with exceptions and RTTI off, and let the engine control memory.
- Are tested on Windows (MSVC), Linux (GCC and Clang) and macOS (Apple Clang).
- Use the zlib license.

Before version 1.0, each minor version of a library can break the API.
