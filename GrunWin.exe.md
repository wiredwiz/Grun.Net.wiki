The GrunWin exe is a graphical tool for testing Antlr4 grammars.  It accepts a number of optional command line flags that can be passed in if you wish it to load a specific grammar, rule or source file.  The usage is as follows

**GrunWin.exe** [*Option flags*]

The supported command line option flags are as follows:

**--grammar \<grammar name>** = The name of the grammar you wish to load.

**--rule \<rule name>** = The parser rule you wish to load.

**--file \<file name>** = The source file you wish to load for parsing.

**--SLL** = Parses the text using Simple LL prediction mode.

**--diagnostics** = Parses the text using LL exact ambiguous detection prediction mode.  (Note that if you specify this option and the SLL option, SLL will take precedence)

**--encoding \<encoding name>** = Instructs GrunWin to use the specified file encoding when loading the specified input file.  If no input file was specified, this option gets ignored.

**--trace** = Displays a list of trace events, demonstrating the the parser's logic when evaluating the tokens and rules.

**--help** = Displays the usage help message for the tool.

**--version** = Displays version information for the tool.

The GrunWin program features a robust text editor, a list of parser erorrs and tabs for display of lexer tokens, the parse tree and trace events.  The editor window supports a heuristic syntax highlighting system that will attempt to identify and color keywords, literals and comments in your source code.  Most panels in the editor are interactive allowing you to select the source in the text editor that corresponds to the entity you are selecting, whether that is an error, lexer token or parse tree node.