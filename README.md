# OpenGL 中文纹理立方体

一个使用 OpenGL 渲染带有中文纹理的旋转立方体的示例程序，支持模型变换（平移、旋转、缩放）和相机控制。

## 功能特点

- 在 3D 立方体表面渲染中文文本（包含多行文本和特殊符号）
- 支持通过键盘控制立方体的平移（WASD + QE）、旋转（方向键 + PageUp/PageDown）和缩放（+/-）
- 轨道式相机控制，可通过鼠标拖动旋转视角
- 使用帧缓冲将文本渲染到纹理，再贴到立方体表面
- 支持中文字符显示（需指定中文字体文件）

## 依赖库

- GLFW：窗口创建和输入处理
- GLEW：OpenGL 扩展加载
- GLM：数学库（矩阵、向量运算）
- FreeType：字体渲染
- SOIL2：纹理加载（本示例未直接使用，但代码结构保留扩展能力）

## 编译运行

### 前提条件

确保系统中已安装以下库：

- libglfw3
- libglew
- libglm
- libfreetype6
- soil2

### 编译命令

```bash
g++ MYcube.cpp -o MYcube.exe -lopengl32 -lglfw3 -lglew32 -lSOIL2 -lfreetype -lgdi32 -luser32 -lkernel32 -finput-charset=utf-8
```

### 运行说明

1. 确保当前目录下存在中文字体文件 `simhei.ttf`（或修改代码中的 `fontPath` 变量指定其他中文字体）

2. 执行编译生成的可执行文件：

   ```bash
   ./MYcube
   ```

   

## 操作指南

| 操作            | 功能                |
| --------------- | ------------------- |
| WASD            | 沿 XZ 轴平移立方体  |
| QE              | 沿 Y 轴平移立方体   |
| 方向键          | 绕 X/Y 轴旋转立方体 |
| PageUp/PageDown | 绕 Z 轴旋转立方体   |
| + (Keypad)      | 放大立方体          |
| - (Keypad)      | 缩小立方体          |
| 鼠标拖动        | 旋转相机视角        |
| ESC             | 退出程序            |

## 代码结构说明

- `initOpenGL()`：初始化所有依赖库和 OpenGL 资源
- `createCube()`：创建立方体的 VAO/VBO，包含顶点位置和纹理坐标
- `loadCharacters()`：加载中文字符到内存，准备渲染
- `initFramebuffer()`：初始化帧缓冲，用于将文本渲染到纹理
- `renderTextToTexture()`：将中文文本渲染到纹理
- `renderLoop()`：主渲染循环，处理输入并渲染场景
- 回调函数：处理键盘输入、鼠标移动和窗口大小变化

## 注意事项

- 中文字体显示依赖指定的字体文件，请确保字体文件存在且支持所需字符
- 如果中文显示异常，可尝试更换其他中文字体（如微软雅黑、宋体等）
- 程序默认窗口大小为 800x600，可通过修改 `WIDTH` 和 `HEIGHT` 变量调整