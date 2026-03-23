# Background
CMake 的典型用法围绕一个或多个名为 `CMakeLists.txt` 的文件展开
习惯称这个文件为 `list file` 或 `CML`

在给定的软件项目中，任何需要向 CMake 提供指令的目录（包括子目录）中都会存在一个 CMakeLists.txt 文件，用于指导 CMake 如何处理该目录及其子目录中的文件和操作

并非软件项目中的每个目录都需要 CML 文件，但强烈建议项目根目录包含一个，这将作为 CMake 在配置期间进行初始设置的入口点


根目录的 CML 文件应始终在文件顶部或附近包含相同的两个命令:

```cmake
cmake_minimum_required(VERSION <specified cmake version>)

project(<project name>)
```

- `cmake_minimum_required()` 是 CMake 为项目开发者提供的兼容性保证，调用此函数后，CMake 将采用指定版本的行为
- `project()` 告诉 CMake，接下来要描述的是一个具有指定名称的独立软件项目（而非类似 shell 的脚本），CMake 收到 project() 命令后，会执行各种检查以确保环境适合构建软件，例如检查编译器和其他构建工具，以及检测主机和目标机器的字节序等属性。

> 接下来的内容将主要关注于 4 个重要指令的用法：
> 
> 1. add_executable()
> 2. add_library()      用于描述软件项目希望生成的输出工件
> 3. target_sources()   用于将输入工件与其各自的输出工件关联起来
> 4. target_link_libraries()    将输出工件彼此关联起来
>
> 这四个命令是大多数 CMake 用法的核心。正如我们将要了解到的，它们足以描述典型项目的大部分需求。

# Building an Excutable

最基本的 CMake 项目是由单个源代码文件构建的可执行文件。对于这种简单的项目，只需要一个包含四个命令的 CMakeLists.txt 文件

> [!NOTE]
> CMake 对于命令的解释并不区分大小写，任何类型的命令形式只要字母相同都是合法的命令，推荐统一使用小写命令

在所有的 CMake 用法中， CML 文件的第一个命令都应该是 `cmake_minimum_required`
在某些高级用法中 `project` 可能不是 CML 文件的第二个命令，先暂且不涉及高级用法

## `add_excutable` 命令

命令将会 *创建一个目标* ，在 CMake 术语中，目标是开发者为一组属性指定的名称
目标可能需要跟踪的属性包括：

- 工件类型（可执行文件，库，头文件集合等）
- 源文件
- 包含目录
- 可执行文件或库的输出名称
- 依赖关系
- 编译器和连接器标志

CMake 提供描述和操作目标及其属性的机制
CMake 命令的文档将会根据操作目标的不同属性解释其功能
目标本身只是名称，可以理解为指向这组属性的句柄

`add_excutable` 的使用方法为直接将目标名作为参数传递到函数中

为目标命名之后可以开始向目标中添加属性，例如要构建和链接的源文件，对应的主要命令为 `target_sources`
`target_sources` 接受目标名称以及一个或多个文件集合作为参数，例如

```cmake
target_sources(MyProgram
        PRIVATE
                main.cxx
)
```

> [!NOTE]
> CMake 中的路径通常分为 绝对路径 和 基于 `CMAKE_CURRENT_SOURCE_DIR` 的 相对路径
> 可以暂时将其理解为基于当前 CML 的位置

每个文件集合都以作用于关键字作为前缀，后续还会进行讨论，简单来说，他们描述了目标的 依赖项 应该如何继承某个属性

通常来说，可执行文件不会被依赖，其他程序和库不需要链接到可执行文件，也不需要继承头文件或者进行类似的操作，所以将使用 `PRIVATE` 作用域，告诉 CMake 属性仅属于 MyProgram，不可继承

> [!NOTE]
> 这条规则几乎适用于所有情况。除了高级和特殊用法之外，可执行文件的作用域关键字应该始终为 `PRIVATE`
> 对于实现文件，无论目标是可执行文件还是库，这条规则也同样适用
> 唯一需要“看到” .cxx 文件的目标就是构建这些文件的目标

# Building a Library

`add_library()` 函数的作用与 `add_excutable` 完全相同，不过是用于构建库的

```cmake
add_library(MyProgram)
```

为了理解库，首先需要理解头文件
头文件并非直接作为翻译单元构建，也就是说，它们并不是构建需求，而是 使用需求
我们需要了解头文件才能构建给定目标的其他部分

头文件的描述方式与实现文件略有不同，他们需要不同的 作用于关键字（aka, not PRIVATE）

为了描述头文件，将需要使用 `FILE_SET`

```cmake
target_sources(MyLibrary
        PRIVATE
                library_implementation.cxx
        
        PUBLIC
                FILE_SET myHeaders
                TYPE HEADERS
                BASE_DIRS
                        include
                FILES
                        include/library_header.h
)
```

首先注意到实现文件依旧使用 scope 关键字 PRIVATE
而将头文件设置为 PUBLIC 文件，这样库的使用者就可以"看到"库的头文件了

## Library 所需的基本属性
scope 关键字之后是 FILE_SET，一组被视为单一整体的文件

一个 FILE_SET 由一下几部分构成：
- `FILE_SET <name>` 是 FILE_SET 的名称，作为 FILE_SET 的句柄
- `TYPE <type>` 是文件类型，常见的是头文件，在 CMake 新版本中也支持如 C++20 标准中定义的 module
- `BASE_DIRS` 是文件的基位置，这些位置将通过 -I 标签告诉编译器以方便编译器查找头文件的位置
- `FILES` 是文件列表，包括了作为对象的文件的集合

> [!PADDING]
> 提供一些简写的方式
> 注意到如果 `FILE_SET` 的名称与类型相同，则无需提供 `TYPE` 字段

```cmake
target_sources(MyLibrary
  PRIVATE
    library_implementation.cxx

  PUBLIC
    FILE_SET HEADERS
    BASE_DIRS
      include
    FILES
      include/library_header.h
)
```

# Linking Together Libraries and Excutables

## `target_link_libraries()` 函数
为了将库文件和可执行文件进行链接，需要使用 `target_link_libraries()` 函数

函数的名称可能让人误解，其语义主要在描述目标之间的关系

```cmake
target_link_libraries(MyProgram
  PRIVATE
    MyLibrary
)
```

## scope 关键字
scope 关键字主要分为 3 类
`PRIVATE`, `INTERFACE`, `PUBLIC`
他们描述了属性在目标中的可用性范围

- `PRIVATE` 属性
仅对拥有该属性的目标可用，即仅目标内可见

- `ITERFACE` 属性
仅对链接了拥有目标的对象可用，拥有目标本身并不具备对于这些属性的访问权限
例如 仅头文件库就是一组 INTERFACE 属性的典型示例，这类库本身不构建任何内容，同样也不需要访问自身的文件

- `PUBLIC` 属性
PUBLIC 属性是上述两种访问控制属性的并集

```cmake
target_sources(MyLibrary
  PRIVATE
    FILE_SET internalOnlyHeaders
    TYPE HEADERS
    FILES
      InternalOnlyHeader.h

  INTERFACE
    FILE_SET consumerOnlyHeaders
    TYPE HEADERS
    FILES
      ConsumerOnlyHeader.h

  PUBLIC
    FILE_SET publicHeaders
    TYPE HEADERS
    FILES
      PublicHeader.h
)
```

> [!NOTE]
> 注意到当 BASE_DIRS 被排除时，将默认使用当前 CML 所在的目录


> [!NOTE]
> cmake 对象出现的顺序并没有严格限制，即使在 add 目标之前使用 target_link_libraries 也没有关系

# Subdirectories

在大型项目的构建中，我们希望确保将命令与它们所处理的文件保持在同一位置

## `add_subdirectory()` 函数

允许我们将位于项目子目录中的 CML 文件纳入其中

```cmake
add_subdirectory(SubdirectoryName)
```

当 CMake 处理子目录中的 CMakeLists.txt 时，该子目录 CML 中描述的所有相对路径都是相对于该子目录的，而不是相对于顶级 CML

