# bazel_clang_format

Run `clang-format` on Bazel C++ targets directly. It's like
[bazel_clang_tidy](https://github.com/erenon/bazel_clang_tidy) but for
`clang-format`.

## usage

<details open><summary>MODULE</summary>

```starlark
# //:.bazelrc
common --registry=https://raw.githubusercontent.com/digiboys/bazel-registry/main
common --registry=https://bcr.bazel.build
```

```starlark
# //:MODULE.bazel
bazel_dep(
    name = "bazel_clang_format",
    version = "0.0.0",
    dev_dependency = True
)
```

</details>

```starlark
# //:.bazelrc
build:clang-format --aspects=@bazel_clang_format//:defs.bzl%check_aspect
build:clang-format --output_groups=report

build:clang-format-fix --aspects=@bazel_clang_format//:defs.bzl%fix_aspect
build:clang-format-fix --output_groups=report
build:clang-format-fix --use_action_cache=false
```

Check formatting with

```sh
bazel build //... --config=clang-format
```

Fix formatting with

```sh
bazel build //... --config=clang-format-fix
```

This will use `clang-format` in your `PATH` and `.clang-format` defined in this
repo.

### using a hermetic toolchain

<details><summary></summary>

To specify a specific binary (e.g. `clang-format` is specified by a hermetic
toolchain like [this](https://github.com/grailbio/bazel-toolchain)), update the
module dependencies and build setting.

```starlark
# //:MODULE.bazel
bazel_dep(name = "toolchains_llvm", version = "1.6.0")

llvm = use_extension("@toolchains_llvm//toolchain/extensions:llvm.bzl", "llvm")
llvm.toolchain(llvm_version = "18.1.8")
use_repo(llvm, "llvm_toolchain")

register_toolchains("@llvm_toolchain//:all")
```

```Starlark
# //:.bazelrc
build:clang-format-base --output_groups=report
build:clang-format-base --@bazel_clang_format//:binary=@llvm_toolchain//:clang-format

build:clang-format --aspects=@bazel_clang_format//:defs.bzl%check_aspect

build:clang-format-fix --aspects=@bazel_clang_format//:defs.bzl%fix_aspect
build:clang-format-fix --use_action_cache=false
```

</details>

### specifying `.clang-format`

<details><summary></summary>

To override the default `.clang-format`, define a `filegroup` containing the
replacement config and update build setting in `.bazelrc`.

```Starlark
# //:BUILD.bazel

load("@bazel_clang_format//:defs.bzl")

filegroup(
    name = "clang-format-config",
    srcs = [".clang-format"],
    visibility = ["//visibility:public"],
)
```

```Starlark
# //:.bazelrc
build:clang-format-base --output_groups=report
build:clang-format-base --@bazel_clang_format//:config=//:clang-format-config
...
```

</details>

### ignoring certain targets

<details><summary></summary>

Formatting can be skipped for certain targets by specifying a filegroup

```Starlark
# //:BUILD.bazel

filegroup(
    name = "clang-format-ignore",
    srcs = [
       "//third_party/lib1",
       "//third_party/lib2",
    ],
)
```

```Starlark
# //:.bazelrc

build:clang-format-base --output_groups=report
build:clang-format-base --@bazel_clang_format//:ignore=//:clang-format-ignore
...
```

</details>

## Requirements

- Bazel 7.x or newer.
- Clang-format 17–22 are tested.
