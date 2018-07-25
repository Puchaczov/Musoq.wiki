### Important notes to read

1. Column names and methods **are case sensitive**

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