# Minishell

> C · POSIX processes · GNU Readline

A small interactive shell for the 42 curriculum. It turns command lines into executable commands while handling quotes, environment expansion, pipes, and redirections.

![Inside a pipeline. Expansion resolves the argument. The pipe joins two commands.](docs/project-diagram.svg)

## From input to execution

| Stage | Code |
| --- | --- |
| Tokenization, syntax, quotes, expansion, and redirections | [`parse/`](parse/) |
| Process execution and pipes | [`execution/execute/`](execution/execute/) |
| Shell built-ins | [`execution/builts/`](execution/builts/) |

Built-ins include `echo`, `cd`, `pwd`, `export`, `unset`, `env`, and `exit`. The parser also handles here-documents.

## Build and try it

Install Make, a C compiler, and GNU Readline development files on a Unix-like system. The [Makefile](Makefile) has a machine-specific Readline search path. Adjust it and the compiler’s header search path as needed for your installation.

~~~bash
make
./minishell
~~~

At the shell prompt, try `echo "$HOME" | wc -c` to exercise both expansion and a pipeline.
