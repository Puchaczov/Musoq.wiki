### How do I make query?

Musoq has very basic client that allows perform queries out of the box. The client is console application with few simple arguments you can pass. Below are basic switches you can use.

* `--q "your query here"` - Put your query here.
* `--addr "127.0.0.1"` - Put address of the service if it's address is different than in application configuration file.
* `--qs "your .fql file here"` - Put file here if you want to load your query from file instead of passing it through the argument.
* `--sd "your file here"` - If you want to store the score of processed file as CSV file. 

For example

`dotnet .\Musoq.console.dll --q "select * from #disk.files('path/to/directory','true')"` which returns table of files in specific folder
