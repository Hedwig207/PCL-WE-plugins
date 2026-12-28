# PCL WE 插件仓库

这里是 PCL WE 启动器的社区插件分发仓库。启动器「下载 → PCL WE 特供 → 插件」页面会读取本仓库根目录的 `index.json`，把列表展示给所有玩家，并在玩家点击「安装到启动器」时下载对应的 `.wclp` 插件包。

## 目录结构

```
index.json          插件索引，启动器直接读取这个文件
plugins/            插件包存放目录，每个插件一个 .wclp 文件
```

## index.json 格式

```json
{
  "plugins": [
    {
      "id": "my-plugin",
      "name": "我的插件",
      "version": "1.0.0",
      "author": "你的名字",
      "description": "一句话说明这个插件做了什么。",
      "file": "https://raw.githubusercontent.com/Hedwig207/PCL-WE-plugins/main/plugins/my-plugin.wclp",
      "homepage": "https://github.com/Hedwig207/PCL-WE-plugins",
      "size": 12345
    }
  ]
}
```

| 字段 | 必需 | 说明 |
| --- | --- | --- |
| `id` | 建议 | 插件唯一标识，全小写，用连字符分隔 |
| `name` | 必需 | 显示名称 |
| `version` | 建议 | 版本号，会显示在标题里 |
| `author` | 建议 | 作者名 |
| `description` | 建议 | 插件说明，支持换行 |
| `file` | 必需 | 插件包的直链地址，一般用 raw.githubusercontent.com |
| `homepage` | 可选 | 项目主页，填了会多出一个「项目主页」按钮 |
| `size` | 可选 | 插件包字节数，用于显示文件大小 |

`index.json` 也可以直接写成数组形式（最外层就是 `[ ... ]`），启动器两种写法都认。

## 插件包格式（.wclp）

`.wclp` 就是一个 ZIP 压缩包，根目录必须包含 `plugin.json`：

```json
{
  "id": "my-plugin",
  "name": "我的插件",
  "version": "1.0.0",
  "author": "你的名字",
  "description": "插件说明",
  "script": "main.vb",
  "lua": "main.lua",
  "pages": [
    { "id": "main", "title": "我的页面", "file": "page.xaml", "scroll": "PanBack" }
  ],
  "hooks": {
    "Startup": [
      { "do": "hint", "text": "插件已加载" }
    ]
  }
}
```

- `script` 与 `lua` 二选一或都写，分别对应 VB 脚本与 Lua 脚本，可以只写其中一种。
- `pages` 声明插件自带的页面，`file` 指向包内的 XAML 文件，页面会出现在插件管理页中并可被导航。
- `hooks` 是声明式动作，不写脚本也能做简单的事情。
- 不想手写时，可以在启动器的「插件管理」里点「生成示例插件」，得到一个可直接运行、也能解压参考的完整示例包。

## 提交插件

1. Fork 本仓库。
2. 把打包好的 `.wclp` 放进 `plugins/` 目录。
3. 在 `index.json` 的 `plugins` 数组里追加一条记录，`file` 指向 `main` 分支上的 raw 地址。
4. 发起 Pull Request，说明插件功能；确认无误后会被合入，之后所有玩家都能在启动器里看到并安装。

请不要提交包含恶意代码、盗号、挖矿、广告弹窗或侵犯他人版权的插件。