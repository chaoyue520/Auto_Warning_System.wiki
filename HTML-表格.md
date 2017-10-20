HTML `表格` 由 `<table>` 标签定义。

* 要有表头：由 `<th>` 标签定义，即 `<th>……</th>` 标签对
* 若干行组成：由 `<tr>` 标签定义，即 `<tr>……</tr>` 标签对
* 每行被分割成若干单元格：由 `<td>` 标签定义。，即 `<td>……</td>` 标签对。td表示table data
* 补充：段落是通过 `<p>` 标签定义的，即 `<p>……</p>` 标签对

#
* 举个栗子

      <table border="1">
      <tr>
      <th>Heading</th>
      <th>Another Heading</th>
      </tr>
      <tr>
         <td>row 1, cell 1</td>
         <td>row 1, cell 2</td>
      </tr>
      <tr>
         <td>row 2, cell 1</td>
         <td>row 2, cell 2</td>
      </tr>
      </table>

* 运行结果如下
      <table border="1">
      <tr>
      <th>Heading</th>
      <th>Another Heading</th>
      </tr>
      <tr>
         <td>row 1, cell 1</td>
         <td>row 1, cell 2</td>
      </tr>
      <tr>
         <td>row 2, cell 1</td>
         <td>row 2, cell 2</td>
      </tr>
      </table>
