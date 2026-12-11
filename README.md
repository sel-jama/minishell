# Minishell

[Parsing and execution architecture](#parsing-and-execution-architecture) · [Implementation map](#implementation-map) · [Prerequisites and useful sessions](#prerequisites-and-useful-sessions)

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

## Parsing and execution architecture

~~~mermaid
flowchart TD
    R["Readline input"] --> T["Tokens, quotes, syntax"]
    T --> X["Environment expansion"]
    X --> C["Commands and redirections"]
    C --> B{"Execution context"}
    B --> P["Shell built-in"]
    B --> F["Fork, pipe, dup2, execve"]
    P --> S["Next prompt"]
    F --> S
~~~

The parser and executor meet at command and argument structures declared in [minishell.h](includes/minishell.h). Quoting affects where text is split and expanded. Redirections and here-documents are processed as command metadata, then execution establishes the appropriate file descriptors.

Built-ins that affect the environment must interact with shell state. The project maintains an environment representation and supplies it to external command execution. Pipe handling creates child execution contexts and waits for results. A pipeline also requires closing unused descriptor copies so a reader can observe end-of-file.

## Implementation map

| Area | Main files |
| --- | --- |
| Prompt and parsing entry | [parse/main.c](parse/main.c) |
| Token boundaries and operators | [parse/tokenise.c](parse/tokenise.c) |
| Variable substitution | [parse/expansion.c](parse/expansion.c) |
| Signal handling | [parse/signals.c](parse/signals.c) |
| Command launch | [execute_cmd.c](execution/execute/execute_cmd.c) |
| Pipes and child coordination | [handling_pipe.c](execution/execute/handling_pipe.c) |

## Prerequisites and useful sessions

The C build uses the repository’s Libft and GNU Readline. The linker path in the Makefile points to a specific Homebrew Cellar installation. Adjust that path and header search paths for the installed Readline version before compiling.

Try a quoted variable, a two-command pipe, a redirected file, and a built-in that changes state.

~~~sh
export SAMPLE=world
echo "hello $SAMPLE"
pwd
echo hello > sample.txt
cat < sample.txt | wc -c
unset SAMPLE
exit
~~~

The first echo yields `hello world`, and `wc -c` should report six bytes. Here-documents and signal behavior have dedicated parser code and should be checked interactively. Bash compatibility and error behavior should be judged against the implemented grammar rather than assumed from the project name.
