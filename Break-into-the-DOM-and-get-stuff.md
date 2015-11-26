# The commands

You can use (currently) five different commands to get stuff from the window. JQuery is a bit too slow for my liking, so I wanted to make something that was a bit quicker when using the DOM, as JQuery can be slow. 

What it will do is add references into its own TH_DAT and make things quicker to run.

`th.add("Avariable",dict.reference.reference_value)`

This adds a variable into the TH_DAT, and makes it easy to select it when you need to, rather than always referencing it in multiple lines of code.

`th("$Avariable")`

`//returns the same thing as doing dict.reference.reference_value`

`$` - gets a value that was stored in TH_DAT

`#` - returns the same as `document.getElementById("everything that came after #")`

`!` - runs a function by getting the javascript variable 