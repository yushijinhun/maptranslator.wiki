## 导言
maptranslator本来是一个用于翻译地图的软件，但事实上也可以用于检查地图（对地图作者而言）。检查的范围如下：
 * 部分命令的格式
 * 命令中的NBT/JSON

此外，maptranslator在检查时还能够处理多次嵌套的命令。下面介绍如何使用maptranslator来检查地图。

## 步骤
首先打开要检查的地图，然后点击 读入。此时如果您的地图中有错误，应当会弹出 解析错误报告。如果没有弹出，或解析错误报告中不包含 无法解析的命令 这一项，则说明**在该软件的检查范围内**，您的地图是没有问题的。

![unresolved commands](https://to2mbn.github.io/maptranslator/images/%E7%94%A8maptranslator%E6%9D%A5%E6%A3%80%E6%9F%A5%E5%9C%B0%E5%9B%BE/unresolved_command.png)

如果有，则代表找到了错误。例如上图中，就存在一个没有转义的错误。选中节点的路径然后按`Ctrl+G`，可以在NBT浏览器中跳到出现错误的节点：

![select node path](https://to2mbn.github.io/maptranslator/images/%E7%94%A8maptranslator%E6%9D%A5%E6%A3%80%E6%9F%A5%E5%9C%B0%E5%9B%BE/select_path.png)

![goto error node](https://to2mbn.github.io/maptranslator/images/%E7%94%A8maptranslator%E6%9D%A5%E6%A3%80%E6%9F%A5%E5%9C%B0%E5%9B%BE/goto_node.png)

由于一个Chunk中会包含大量的节点，全部显示可能造成卡顿，因此NBT浏览器中只会显示与错误的节点同一级的节点。如果您想查看上一级节点，可以按`Ctrl+U`。如果您只想显示某一个节点的子节点，那您需要先选择该节点，然后按`Ctrl+I`。

在上面的例子中，我按下了`Ctrl+U`：

![up to upper level](https://to2mbn.github.io/maptranslator/images/%E7%94%A8maptranslator%E6%9D%A5%E6%A3%80%E6%9F%A5%E5%9C%B0%E5%9B%BE/go_back.png)

此时可以看到该命令方块的坐标为`(-7, 39, 27)`，接下来只需要进入游戏改正错误即可。
