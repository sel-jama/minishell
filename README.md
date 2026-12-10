# Minishell

~~~sh
export GREETING=hello
echo "$GREETING" | wc -c
~~~

The second command sends six bytes to `wc`: five letters and the newline produced by `echo`. This exercises variable expansion, double-quote handling, a built-in, a pipe, and an external command in a single line.

### Where that line goes

1. [Tokenization](parse/tokenise.c) and [quote handling](parse/quotes.c) process the command line.
2. [Expansion](parse/expansion.c) resolves environment variables.
3. [Execution](execution/execute/) connects the pipeline. [Built-ins](execution/builts/) handle commands including `echo`, `cd`, `pwd`, `export`, `unset`, `env`, and `exit`.

The shell also supports redirections and here-documents.

### Start a session

Install GNU Readline, Make, and a C compiler. Check the machine-specific Readline path in the [Makefile](Makefile) and adjust library and header paths for your system. Run `make`, then `./minishell`.
