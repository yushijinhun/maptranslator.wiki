## Basic Operations
First, we need to open the world that we want to translate.

![open world dialog](https://to2mbn.github.io/maptranslator/images/user_tutorial/load_map.png)

A dialog with title 'Choose NBT version' will be shown. Normally, the input version should be the same as the output version. You need to choose the NBT version according to the Minecraft version of the map.

Then, we come to the main interface.

![main interface(not loaded)](https://to2mbn.github.io/maptranslator/images/user_tutorial/main_init.png)

There are three windows: 'Original texts', 'Translate' and 'NBT Explorer'.

All the strings that need to be translated are displayed in 'Original texts'.
Double click on one string, and it will be added to 'Translate' window, where you can edit the translations.
You can find the source of a string in 'NBT Explorer' window, so that you are able to translate it according to the context.

Now, let's click on the Load button. (Notice that the time spent in loading depends on the size of the world, usually a few minutes)
> If you don't want to translate some specific strings, you can add them to 'Ignored strings'. One line per string, and each line is a regex.

Some strings may be unable to resolve, and a dialog will be shown as below:

![parsing error report](https://to2mbn.github.io/maptranslator/images/user_tutorial/parsing_warnings.png)

Usually this is caused by malformed json/nbt, but maybe caused by bugs.
For the first case, just ignore it.

The strings that need to be translated will be displayed in 'Original texts' when finishing loading.

![original texts(loaded)](https://to2mbn.github.io/maptranslator/images/user_tutorial/loaded_strings.png)

Double click on a string:

![add a string to 'translate'](https://to2mbn.github.io/maptranslator/images/user_tutorial/add_string.png)

You can edit the translation in the dialog. Press `Ctrl+Enter` to commit.

To edit a translation that already exists in 'Translate' window, you can double click on it, or press `Ctrl+Enter` and reopen the dialog shown above.

> Notice that because of a bug of JavaFX, when editing in the table, you can only press `Enter` to commit.
> Multi-line strings can only be edited in 'Translate' dialog.

The original texts that you have translated are highlighted with green in 'Original texts' window, so that you can easily tell the strings that haven't been translated.
Double click on a original text in 'Translate' window, the corresponding text in 'Original texts' window will be selected.
Pressing `Delete` will delete the row selected in 'Translate' window.

`Import` and `Export` buttons are used to load/save the content in the table.

Pressing `Ctrl+F` in 'Original texts' window will show the find box.

> The text in the find box is a regex.

![find(original texts)](https://to2mbn.github.io/maptranslator/images/user_tutorial/find.png)


## Using the NBT Explorer
'NBT Explorer' shows the source of a string.

Select a string in 'Original texts' window, open the context menu, and click on 'Find appearances'.

![find appearances(nbt explorer)](https://to2mbn.github.io/maptranslator/images/user_tutorial/nbt_explorer.png)

A string can appear more than one time in a world. You can press `Ctrl+N`/`Ctrl+P` to find the next/previous appearance.

The strings that need to be translated are highlighted with green in 'NBT Explorer'.


## Shortcut keys
|Context|Key|Description|
|----|----|----|
|Original texts|`Ctrl+C`|Copy selected string|
|Original texts|`Ctrl+F`|Show find box|
|Original texts|`Esc`|Hide find box|
|Original texts|`Ctrl+G`|Show the source of selected string in 'NBT Explorer'|
|Translate|`Ctrl+Enter`|Edit selected translation in pop-up dialog|
|Translate|`Delete`|Delete selected translation|
|Translate(Dialog)|`Ctrl+Enter`|Submit translation|
|NBT Explorer|`Ctrl+N`|Find next|
|NBT Explorer|`Ctrl+P`|Find previous|
|NBT Explorer|`Ctrl+;`|Clear find content|
|NBT Explorer|`Ctrl+G`|Show 'Go to node' dialog|
|NBT Explorer|`Ctrl+O`|Copy the raw string of selected node<sup>\[1\]</sup>|
|NBT Explorer|`Ctrl+C`|Copy the value of selected node|
|NBT Explorer|`Ctrl+Q`|Copy the path of selected node|
|NBT Explorer|`Ctrl+U`|Back to upper node|
|NBT Explorer|`Ctrl+I`|Go into selected node|
|NBT Explorer|`Ctrl+S`|Show in 'Original texts'|
|NBT Explorer|`Ctrl+E`|Edit selected node|
|Parsing error report|`Ctrl+G`|Go to the node which matches the selected path<sup>\[2\]</sup>|

\[1\]: Some commands/JSON/NBT strings cannot be in the same format as input(raw string) after parsing, they will be shown in 'Strings that cannot be ensured to be in the same format as input when outputting' in 'Parsing error report'.

\[2\]: In 'Parsing error report'，the title of each error is the path of the node. Press `Ctrl+G` after selecting the path, and the corresponding node will be shown in 'NBT Explorer'.
