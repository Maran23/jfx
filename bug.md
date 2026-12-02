# [Linux] Static libjavafx_iio.a is not an ar archive and still exposes libjpeg symbols

## JBS description

Since JDK-8211362, static Linux builds (`-PSTATIC_BUILD=true`) create `libjavafx_iio.a` with `ld -r`.
The result is a relocatable ELF object and not an `ar` archive, unlike all other static JavaFX libraries:

- `ar t libjavafx_iio.a` fails, as does any other tool that reads the archive
- It is always linked into the binary, even when unused

The partial link (`ld -r`) was introduced, so that the hidden symbols can be removed with `objcopy`. The build never
does that. The bundled libjpeg symbols are still global, so linking with another library that defines them fails with
"multiple definition".

Steps to reproduce:

    gradlew -PSTATIC_BUILD=true sdk
    file build/sdk/lib/libjavafx_iio.a   # ELF 64-bit LSB relocatable
    ar t build/sdk/lib/libjavafx_iio.a   # file format not recognized
    nm build/sdk/lib/libjavafx_iio.a | grep " T jpeg_"

## PR description

Static Linux builds now create `libjavafx_iio.a` in three steps:

1. `ld -r` merges all object files into one (as before)
2. `objcopy --localize-hidden` makes the hidden symbols local, which is only possible after merging
3. `ar rcs` creates the archive

Only `JNIEXPORT` symbols and the other symbols with default visibility (`GetEnv`, `ThrowByName`) remain global,
the same set as in `libjavafx_iio.so`. Shared builds and other platforms are unaffected.

The JDK also runs `ld -r`, `objcopy` and `ar` for static libraries when using clang on Linux (`Link.gmk`). There,
`objcopy` only removes a section.

Note: A consumer that uses `libjavafx_iio.a` as a raw object file now needs to use it as an archive.

Tested on Linux x64 (GNU binutils): static `sdk` build, shared iio build, linking with another library that defines
the same jpeg symbols.

## Background

- **Object file (`.o`)**: compiled code of one source file, calls into other files are still unresolved
- **`ar` archive (`.a`)**: a static library, which is a container of object files with a symbol index. The linker only
  takes the object files that are needed
- **`ld`**: the linker, combines object files and libraries into a program or shared library
- **`ld -r`**: partial link, only merges object files into one bigger object file
- **Hidden symbol**: not exported from a shared library, but still visible when linking statically
- **Local symbol**: only visible inside its own object file, so it can not clash
- **`objcopy`**: rewrites an object file, here it turns hidden symbols into local ones
