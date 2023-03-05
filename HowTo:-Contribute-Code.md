Contributing code to a large codebase like this one is often difficult. To give you some help for your first tries, we created this guideline. In case of doubt, do not hesitate to get in touch. Any feedback is welcome and will be added to this guide to smoothen the process even further.

## Structure of the codebase
We organize the whole codebase in distinct sections: GUI, Kernel and some smaller folders

- GUI: contains classes and functions specific for the graphical user interface
- Kernel: contains classes and functions needed by the calculation core
- Common: contains some common functionalities, which are used especially by the GUI but sometimes also by the Kernel
- wxGrid: cintains patches for the wxGrid implementation of the compiler
- wxScintilla: contains patches and lexer for the Scintilla embedded within wxWidgets

## Necessary tools
For the moment, we only support a Code::Blocks project. The team is working on adding a possibility to use VS Code to develop, but we require newertheless that all changes are compilable within Code::Blocks. There's no plan to migrate completely to VS Code.

We work on a GCC distribution called TDM-GCC, where we also supply a complete toolchain with all necessary binaries right here: [TDM-GCC-32](https://sourceforge.net/projects/numere/files/Compiler%20suite%20for%20building%20NumeRe/TDM-GCC-32-920-Compiler-Suite-for-NumeRe.7z/download)

## Coding style
We follow ANSI style with scoping braces in their own lines, but we also have an auto formatter, so you may follow your own conventions here. However, we require that you use whitespaces between operators and operands, which makes the code far more readable than without. We won't accept contributions, which are not readable.

We have kind of a naming convention with variable type prefixes, but we do not enforce that you follow this convention. It is far more important that you name your variables in a way that their purpose is kind of obvious.

Please add comments to your code (preferrably line comments in their own lines before the described section). We will not accept contributions adding code without any descriptive comments (fixing a typo does not need a comment, of course). Furthermore, each function added needs a Doxygen header following the TeX-like notation. Have a look into the codebase to get an impression how we implement that.

## Tasks to be done
The issues here on github list the tasks you need to do while contributing changes. Please describe within the issue, what you've changed in an understandable manner and, for the implementation test, please list also, how you tested your change. Please add also a short summary of your change to the changes log.

Some changes do not need any changes in the documentation or the language files. That's fine, please select the corresponding option within the issue.