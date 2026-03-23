# Getting CMake

使用 `cmake --version` 来验证安装
> CMake 在大多数软件包仓库中都有提供
> 它也是 Visual Studio 的一个组件
> 甚至可以从 Python 包索引 (PyPI) 安装
> 此外，大多数面向 C/C++ 的 CI/CD 运行器的基础镜像中通常都包含 CMake

与其他程序一样，CMake 需要添加到 PATH 中才能在 shell 中运行。您可以通过运行任何 CMake 命令来验证 CMake 是否可用

# CMake 生成器
CMake 是一个 **配置程序** ，有时也被称为“元”构建系统

CMake 并不最终负责运行生成软件构建的命令
相反，CMake 会根据项目、环境和用户提供的配置信息生成构建系统

CMake 支持多种构建系统作为此配置过程的输出
这些 输出后端 被称为“生成器”，因为它们生成构建系统

使用 `cmake --help` ，其输出中的 generator 条目给出了当前 cmake 安装支持的生成器信息
例如：

```shell
❯ cmake --help

...

Generators

The following generators are available on this platform (* marks default):
  Green Hills MULTI            = Generates Green Hills MULTI files
                                 (experimental, work-in-progress).
* Unix Makefiles               = Generates standard UNIX makefiles.
  Ninja                        = Generates build.ninja files.
  Ninja Multi-Config           = Generates build-<Config>.ninja files.
  Watcom WMake                 = Generates Watcom WMake makefiles.
  CodeBlocks - Ninja           = Generates CodeBlocks project files
                                 (deprecated).
  CodeBlocks - Unix Makefiles  = Generates CodeBlocks project files
                                 (deprecated).
  CodeLite - Ninja             = Generates CodeLite project files
                                 (deprecated).
  CodeLite - Unix Makefiles    = Generates CodeLite project files
                                 (deprecated).
  Eclipse CDT4 - Ninja         = Generates Eclipse CDT 4.0 project files
                                 (deprecated).
  Eclipse CDT4 - Unix Makefiles= Generates Eclipse CDT 4.0 project files
                                 (deprecated).
  Kate - Ninja                 = Generates Kate project files (deprecated).
  Kate - Ninja Multi-Config    = Generates Kate project files (deprecated).
  Kate - Unix Makefiles        = Generates Kate project files (deprecated).
  Sublime Text 2 - Ninja       = Generates Sublime Text 2 project files
                                 (deprecated).
  Sublime Text 2 - Unix Makefiles
                               = Generates Sublime Text 2 project files
                                 (deprecated).
```

因此，使用 CMake 需要某个构建程序能够使用此生成器的输出。Unix Unix Makefiles Ninja 和 Visual Studio 生成器需要兼容的 make 、 ninja 和 Visual Studio 安装分别进行。

使用 `-G` 参数指定使用特定的生成器生成构建系统
当需要使用某个生成器重新生成构建系统时，需要删除已经存在的其他构建系统避免干扰

# Single and Multi-Configuration Generators

在大多数情况下， 可以将底层的构建系统如 `ninja` 或 `cmake` 看作是实现细节，不用特别关心
但是，仍然需要关注生成器的一个重要属性：生成器是否支持 *单配置构建* 或 *多配置构建*

软件构建版本包括多个变体: `Debug`, `Release`, `RelWithDebInfo`, `MinSizeRel`，每个变体都有自己独特的属性

> [!NOTE]
> 构建配置 build configuration 和 构建类型 build type 这两个术语是同义词
> 对于仅支持单个变体的 单配置生成器 ，生成的变体通常被称为“构建类型”
> 在处理 多配置生成器 时，可用的变体通常被称为“构建配置”
> 
> 在构建时选择一个变体通常被称为“选择配置”，用来表述 configuration 的 flags 和 variables 被称为 “配置 config”
> 然而，这种约定并非普遍适用。技术文档和日常用语中经常混用这两个术语
> 在泛指单配置和多配置生成器的语境中， Configuration 和 config 被认为是更准确的表达方式

- 使用单配置生成器时，build type 通过 CMAKE_BUILD_TYPE 这一环境变量来指定，也可以通过在运行 cmake 时使用参数选项 `-DCMAKE_BUILD_TYPE=<config>` 来显式指定
- 使用多配置生成器时，需要指定 build configuration，可以通过构建系统特定的机制或者使用参数选项 `--build` `--config` 来指定

# Other Usage Basics

提供一些额外的常用 cmake 参数选项以供参考：

- `-S <dir>` 指定项目 **根目录**，cmake 将在 `dir` 中寻找要构建的项目，该目录中需要包含根 `CMakeLists.txt` 文件，如果没有指定，则默认参数 cmake 进程工作目录
- `-B <dir>` 指定 **构建目录**, cmake 将生成的构建系统的文件以及构建系统运行时生成的构建产物输出到该目录，如果没有指定，则默认参数 cmake 进程工作目录
- `--build <dir>` 在指定的 **构建目录** 中运行构建系统。这是一个适用于所有生成器的通用命令。对于 multi-configuration generators，通过 `cmake --build <dir> --config <cfg>` 请求所需的配置
