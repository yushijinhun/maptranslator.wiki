## Introduction
maptranslator is a software used to translate Minecraft maps. However, to mapmakers, it can also be used to check maps.

The range of checking:
 * Formats of some commands
 * NBT/JSON in commands

Parsing commands that are multi-level nested is also ok.

## Steps
First, open the map that you want to check, and click on Load. When finishing loading, a 'Parsing error report' window will be shown if there is an error in the map. If no window is pop-up, or the 'Parsing error report' doesn't contains 'Unresolved commands', it shows that no error is found.

![unresolved commands](https://to2mbn.github.io/maptranslator/images/%E7%94%A8maptranslator%E6%9D%A5%E6%A3%80%E6%9F%A5%E5%9C%B0%E5%9B%BE/unresolved_command.png)

In the screenshot above, a error of missing escaping is found.
Select the path of the node, press `Ctrl+G`, and the node will be shown in 'NBT Explorer'.

![select node path](https://to2mbn.github.io/maptranslator/images/%E7%94%A8maptranslator%E6%9D%A5%E6%A3%80%E6%9F%A5%E5%9C%B0%E5%9B%BE/select_path.png)

![goto error node](https://to2mbn.github.io/maptranslator/images/%E7%94%A8maptranslator%E6%9D%A5%E6%A3%80%E6%9F%A5%E5%9C%B0%E5%9B%BE/goto_node.png)

For performance purpose, only the siblings of the error node will be shown. Press `Ctrl+U` if you want to view the upper-level nodes. If you only want to view the children of a node, you need to select the node and press `Ctrl+I`.

In the example above, I pressed `Ctrl+U`:

![up to upper level](https://to2mbn.github.io/maptranslator/images/%E7%94%A8maptranslator%E6%9D%A5%E6%A3%80%E6%9F%A5%E5%9C%B0%E5%9B%BE/go_back.png)

Now, we can see the location of the command block is `(-7, 39, 27)`. The next step is just to correct the mistake.
