### Important notes to read

1. Column names and methods **are case sensitive**
2. Keywords are not case sensitive.

### Select and Where clause

### Group by and Having operators

### CTE

### Usefull language specific features

1. Complex object accessing
2. Like / not like operators
3. RLike / not rlike operators
4. Contains operator
5. In operator

### Set operators

### Joins support

### How do I know what parametrs can I pass to my source?

### How do I know what columns can I use?

Each plugin can be queried for columns it has by typing `desc #schema.method(...,params)`. Every single plugin supports it out of the box even if it's third party plugin. See example below.

`desc #os.files('path/to/folder', 'false')` 

may shows

<table>
<thead>
<tr>
<td>Name</td>
<td>Index</td>
<td>Type</td>
</tr>
</thread>
<tbody>
<tr>
<td>Name</td>
<td>0</td>
<td>String</td>
</tr>
<tr>
<td>CreationTime</td>
<td>1</td>
<td>DateTime</td>
</tr>
<tr>
<td>FullName</td>
<td>2</td>
<td>String</td>
</tr>
</tbody>
</table>

Which means that the virtual table has 3 columns `Name`, `CreationTime`, `FullName` (Hint: real disk plugin has more columns).

### Why must I type parameters for source?

Because the source is computed on the fly. There is no limitation for the plugin to provide different columns while passing different parameters.