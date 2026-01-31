# Godot 4 C# VSCode 启动配置
使用这个启动配置，可以在 VSCode 里直接运行游戏并调试、运行指定的场景并调试、或者调试已经启动的游戏。

## 安装
1. 请将`.vscode`文件夹复制到您的项目文件夹下。


2. 请安装 VSCode 扩展 `Command Variable`，开发者为 `rioj7`。
这个扩展用于读取设置中配置的Godot路径，以及读取用户输入的场景文件路径。


![安装扩展](images/install-commandvariable.png)

## 配置
打开`.vscode/settings.json`文件，修改`godot.path`字段的内容，将后面的内容修改为您的 Godot 编辑器可执行文件的路径。您需要将原始路径处理成配置文件可以接受的样式，阅读以下指示，并按照下文的 Windows 范例或 MacOS 范例操作。

* 字符串内的内容必须是JSON，开头和结尾需要加上`\"`，组成JSON字符串开头和结尾的引号。
例如，如果文件路径为`/Documents/Godot Mono 4.4.1.exe`，那么需要设置的字段内容为`\"/Documents/Godot Mono 4.4.1.exe\"`。
* Windows 路径最好使用正斜杠`/`替代反斜杠`\`，避免处理JSON字符串内的反斜杠转义。
* 对于 MacOS，可执行文件位于程序包`.app`文件夹下的`/Contents/MacOS/Godot`。

### Windows 范例
如果您的 Godot 编辑器可执行文件路径为 `D:\Godot Engine\Godot Mono 4.4.1.exe`


1. 首先将所有反斜杠修改为正斜杠：`D:/Godot Engine/Godot Mono 4.4.1.exe`
2. 然后在开头和结尾添加`\"`：`\"D:/Godot Engine/Godot Mono 4.4.1.exe\"`
3. 将处理好的路径插入进 `"godot.path": ""` 后面的空引号里，插入后应为：
```json
{
    "godot.path": "\"D:/Godot Engine/Godot Mono 4.4.1.exe\""
}
```

### MacOS 范例
如果您的 Godot 编辑器程序包路径为`/Applications/Godot Mono 4.4.1.app`


1. 首先定位到程序包文件夹内的实际可执行文件：`/Applications/Godot Mono 4.4.1.app/Contents/MacOS/Godot`
2. 然后在开头和结尾添加`\"`：`\"/Applications/Godot Mono 4.4.1.app/Contents/MacOS/Godot\"`
3. 将处理好的路径插入进`"godot.path": ""`后面的空引号里，插入后应为：
```json
{
    "godot.path": "\"/Applications/Godot Mono 4.4.1.app/Contents/MacOS/Godot\""
}
```

## 使用方法
在 VSCode 中打开您的项目文件夹，点击左侧栏的`运行和调试`按钮，

![运行和调试](images/use-vscoderun.png)

1. Play：编译并运行游戏。
2. Play Scene：编译并运行指定场景。点击后会在VSCode顶部弹出输入框，输入`res://xxxx.tscn`场景路径
3. Attach：附加到一个已经在运行的游戏。点击后会在VSCode顶部弹出选择进程输入框，输入`godot`来筛选。如果您同时打开了编辑器和游戏，会有两个godot进程，选择游戏进程来把调试器挂载到游戏上。
4. Play w/o Build：不编译，直接运行游戏。
4. Play Scene w/o Build：不编译，直接运行指定场景。

通过这种方式启动游戏或启动调试器，就可以在 VSCode 里对游戏或编辑器里运行的 C# 脚本进行调试。

如果直接从编辑器内运行，依旧无法调试。需要从 VSCode 里启动游戏来调试。

# 错误排除
如果在运行时弹出类似 `Unexpected token 'x', "xxx" is not valid JSON` 的错误，则是因为`settings.json`里配置的路径文本不是JSON格式，请仔细按照上文的配置部分，处理程序文件的路径。