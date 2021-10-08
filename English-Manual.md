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

# Selecting Cells

Holding down the `Ctrl` key and click a cell to select multiple cells.
Holding down the `Shift` key and click a cell to select a rectangular range that includes the two selected cells.

# Global Setting

![Global Setting](https://github.com/t-hamano/flexible-table-block/wiki/images/global_setting_01.jpg)


## Default Table Style, Cell Style

![Default Table Style, Cell Style](https://github.com/t-hamano/flexible-table-block/wiki/images/global_setting_02.jpg)

プラグインをインストール・有効化した後に、「**グローバル設定**」よりテーブルのデフォルトスタイルを設定する事をお勧めします。
これにより、ブロックを挿入する度に同じスタイルを毎回設定する手間を省く事が出来ます。

**デフォルトのテーブルスタイル・セルスタイルは、全てのFlexible Table Blockに適用されます。**

個別にブロックの設定を上書きしたい場合は、ブロックを選択し、右サイドバーより設定を行って下さい。

## Responsive breakpoint

![Responsive breakpoint](https://github.com/t-hamano/flexible-table-block/wiki/images/global_setting_03.jpg)

テーブルの横スクロール、またはモバイルでセルを縦に並べる時に、基準となるブレークポイントを設定します。

**ブレークポイントの設定は、全てのFlexible Table Blockに適用されます。**

## Options

![Options](https://github.com/t-hamano/flexible-table-block/wiki/images/global_setting_04.jpg)

* **Show section labels in the editor**

ブロックエディター上で、テーブルのセクション（ `<thead>` / `<tbody>` / `<tbody>` ）の右上にラベルを表示します。
このラベルをクリックすると、そのセクション内の全てのセルが選択されます。

* **Show insert row/column and select row/column buttons in the editor**

ブロックエディター上で、テーブルに行列の挿入・選択・削除ボタンを表示します。
このボタンを使用して、行・列の選択・追加・削除などを簡単に行う事が出来ます。

* **Focus insert/select buttons, select row/column buttons, section label from being focused when moving with the crosshairs**

キーボードの十字キーを使用してセルを移動した時に、行・列の選択・追加・削除ボタンにフォーカスを当てます。
これは、キーボードで操作するユーザー向けの設定です。

* **Show dot on th tag in the editor**

ブロックエディター上で、テーブル内の `th` タグであるセルの右上にドットを表示します。
これは、セルが `th`・`td` タグのどちらであるか、見た目で判断したい時に便利です。

* **Show global settings link to non-administrative users**

管理者以外のユーザがブロックエディターでこのブロックを挿入した時に、サイドバーに「グローバル設定」ボタンを表示します。
管理者以外にグローバル設定の変更を許可したくない場合は、この設定をオフにして下さい。