# Repository Guidelines

## 项目结构与模块

- `engine/`：C++ 引擎源码，按 `application`、`core`、`video`、`audio`、`input` 分模块；Windows 窗口实现在 `application/win32/`，OpenGL ES 2.0 渲染实现在 `video/gles2/`。
- `engine/third_party/`：图形 SDK、FreeImage、kazmath 等依赖。Android、iOS、音频、输入及 D3D9 部分主要为占位框架，不能视为完整实现。
- `samples/easy2d_test/`：Windows 演示程序，也是手动验证入口；图片与 GLSL 着色器位于 `build/vs2008/bin/res/`。
- `build/vs2008/`：已跟踪的解决方案与工程文件；新增源码时同步更新对应 `.vcproj`。目录说明统一命名为 `README.md`。

## 构建与本地运行

使用安装了 C++ 工具链的 Visual Studio 2008，在其开发者命令环境中从仓库根目录执行：

```powershell
devenv build\vs2008\easy2d.sln /Build "Debug|Win32"
```

该命令构建调试配置。若示例链接时找不到引擎库，先构建 `application`、`video` 项目。将同一套 GLES2 SDK 的头文件、导入库分别放入 `engine/third_party/win32/include/`、`lib/`；运行时让匹配的 EGL、GLES2 和 FreeImage DLL 位于程序目录或 `PATH`。

```powershell
Push-Location build\vs2008\bin
.\easy2d_test_d.exe
Pop-Location
```

从此目录运行可解析相对路径 `res/`。示例引用了仓库未提供的图片，运行前须补齐资源或明确修改为现有图片。

`premake4.exe vs2008` 是历史生成命令；当前脚本仍引用旧目录，修正前不要用它覆盖现有工程。Release 配置也需单独核对依赖与输出路径。

## 编码风格与命名

保持 VS2008 兼容，避免直接引入 C++11 及更新语法。沿用相邻代码的 Tab 缩进和括号布局；类名采用 `GLES2Texture`，接口使用 `ITexture`，方法使用 `createTexture`，成员使用 `mWidth`。引擎代码放入 `easy2d` 命名空间。

保留现有源码编码与换行，尤其注意声明为 GB2312 的工程文件。仓库未配置格式化或 lint 工具，避免整文件格式化及无关改动。

## 测试与验证

目前没有自动化测试框架、覆盖率门槛或统一测试命名规则。修改后构建受影响模块，并运行示例检查窗口启动、纹理加载、透明混合、二维投影和正常退出。渲染改动提供前后截图，缺陷修复附复现步骤；无法运行时说明缺少的工具或资源，不宣称测试通过。

## 提交与拉取请求

按功能模块拆分提交，沿用 `类型(模块): 简体中文说明`，例如 `fix(texture): 修正透明通道上传`。标题简短明确，必要时空行后说明原因与验证结果；保留首次提交中的 LICENSE。

PR 说明问题、修改范围、验证步骤与已知限制；有相关 issue 时关联，视觉变化附截图。不要混入本地生成的可执行文件、调试产物或无关依赖更新。

## Android 联调约定

涉及 Android 安装、启动、触摸、网络或性能验证时，优先使用本机 MuMu 模拟器。若模拟器或 ADB 不可用，先说明具体状态，再选择其他环境。
