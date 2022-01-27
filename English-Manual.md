![Flexible Table Block](https://github.com/t-hamano/flexible-table-block/wiki/images/screenshot.png)


"Flexible Table Block" is a custom block plugin for the WordPress block editor that allows you to create tables in any configuration.

# Features

## Merge and Split Cells

![Merge and split cells](https://github.com/t-hamano/flexible-table-block/wiki/images/feature_01.jpg)

You can merge or split cells from multiple selected cells.

## Flexible Styling

![Flexible styling](https://github.com/t-hamano/flexible-table-block/wiki/images/feature_02.jpg)

You can set various styles for each tag of table ( `<table>` ), cell ( `<th>` / `<td>` ), and caption ( `<figcaption>` ) indivisually.

## Advanced UI

![Advanced UI](https://github.com/t-hamano/flexible-table-block/wiki/images/feature_03.jpg)

You can easily select a batch of cells in a section, or select, add, or delete rows and columns with the buttons.

## Responsive Support

![Responsive support](https://github.com/t-hamano/flexible-table-block/wiki/images/feature_04.jpg)

You can set the table to scroll horizontally on both Desktop and mobile, and arrange cells vertically on mobile.

The breakpoints for switching between Desktop and mobile can be changed freely.

***

# Selecting Cells

Holding down the `Ctrl` key and click a cell to select multiple cells.

Holding down the `Shift` key and click a cell to select a rectangular range that includes the two selected cells.

***

# Global Setting

![Global Setting](https://github.com/t-hamano/flexible-table-block/wiki/images/global_setting_01.jpg)


## Default Table Style, Cell Style

![Default Table Style, Cell Style](https://github.com/t-hamano/flexible-table-block/wiki/images/global_setting_02.jpg)

It is recommended to set the default style of the table from "**Global Settings**" after installing and activating this plugin.

This will save you the trouble of setting the same style every time you insert a block.

**The default table style and cell style are applied to all Flexible Table Blocks.**

Select the block and change settings from the right sidebar if you want to override the settings of a block individually.

## Responsive breakpoint

![Responsive breakpoint](https://github.com/t-hamano/flexible-table-block/wiki/images/global_setting_03.jpg)

Set a breakpoint when scrolling horizontally or stack on mobile in the table.

**The breakpoint setting is applied to all Flexible Table Blocks.**

## Options

![Options](https://github.com/t-hamano/flexible-table-block/wiki/images/global_setting_04.jpg)

* **Show section labels in the editor**

Show labels in the upper right corner of a section of the table ( `<thead>` / `<tbody>` / `<tbody>` ) in the block editor.

All cells in section are selected by clicking on this label.

* **Show insert row/column and select row/column buttons in the editor**

Show the Insert, Select, and Delete Matrix buttons on the block editor.

You can easily select, add, and delete rows and columns by using this button.

* **Focus insert/select buttons, select row/column buttons, section label from being focused when moving with the crosshairs**

Focuses on the Select, Add, and Delete buttons for rows and columns when you move cells using the keyboard's crosshairs.

This is a setting for users who operate with the keyboard.

* **Show dot on th tag in the editor**

Show a dot in the upper right corner of cells that is `th` tag in the block editor.

This is useful when you want to determine whether a cell is `th` or `td` tag by its appearance.

* **Use the TAB key to move cells**

Pressing the `Tab` key will give focus to the next cell.

The previous cell will be focused if you hold down the `Shift` key while pressing the `Tab` key.

* **Keep the contents of all cells when merging cells**

Keeps the contents of all cells and leaves them in the merged cell when merging cells

Turn it on according to your usage situation.

* **Show global settings link to non-administrative users**

"Global Settings" button will be displayed in the sidebar when a non-administrative user inserts this block in the block editor.

Turn off this setting if you do not want to allow non-administrators to change the global settings.