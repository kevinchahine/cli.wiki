Welcome to the cli wiki!

Here is some things cli can do very easily.

Show each character in a different color with just a few lines of code.

`#include <cli/iocolor.h>`
`#include <cli/color.h>`

`#include <iostream>`

`using namespace std;`

`int main()`
`{`
	`cout`
		`<< cli::color::red << "===============\n"`
		`<< cli::color::green << "=== CLI LIB ===\n"`
		`<< cli::color::blue << "===============\n";`

	`cout `
		`<< cli::color::blue << '='`
		`<< cli::color::brown << '='`
		`<< cli::color::cyan << '='`
		`<< cli::color::green << '='`
		`<< cli::color::cyan << '='`
		`<< cli::color::red << '='`
		`<< cli::color::magenta << '='`
		`<< cli::color::yellow << '='`
		`<< cli::color::lightgray << '='`
		`<< cli::color::gray << '='`
		`<< cli::color::lightblue << '='`
		`<< cli::color::lightgreen << '='`
		`<< cli::color::lightcyan << '='`
		`<< cli::color::lightred << '='`
		`<< cli::color::lightmagenta << '='`
		`<< cli::color::brown << '='`
		`<< cli::color::white << '='`
		`<< '\n';`

    `return 0;`
`}`

![](https://github.com/kevinchahine/cli/blob/stable/Screenshot%202021-02-11%20235612.png) 

A checkerboard to play chess, checkers or whatever.
![](https://github.com/kevinchahine/cli/blob/stable/Screenshot%202021-02-11%20234706.png)

Here it shows the different colors that can your console/terminal can show.
![](https://github.com/kevinchahine/cli/blob/stable/Screenshot%202021-02-11%20234803.png)