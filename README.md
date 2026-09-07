# Minishell

A collaborative Unix shell written in C by rspinell and xiribar. It combines tokenization, expansion, parsing, and execution with built-ins, pipelines, redirections, heredocs, and signal handling.

**42 Common Core · Rank 03** · [Curriculum hub](https://github.com/Rspinelli93/42-Common-Core) · [All projects](https://github.com/Rspinelli93/Rspinelli93/blob/main/PROJECTS.md)

## Build and run

Requirements: C compiler, Make, and GNU Readline development headers/libraries.

```bash
git clone https://github.com/Rspinelli93/Minishell.git
cd Minishell
make
./minishell
```

The Makefile includes Readline paths under `/usr/local/opt/readline`. Adjust CFLAGS/LDFLAGS if your installation is elsewhere.

## Using the project

Try these commands inside the shell:

```bash
pwd
echo "Hello from Minishell"
printf 'one
two
' | wc -l
echo hello > output.txt
cat < output.txt
exit
```

Built-ins include `echo`, `cd`, `pwd`, `export`, `unset`, `env`, and `exit`. The parser and executor handle pipes, `<`, `>`, `>>`, and heredocs; the expander handles environment variables and exit status.

The implementation is organized into `tokenizer/`, `expander/`, `parser/`, `executor/`, `built_in/`, `signals/`, and `free/`. It is a 42 shell project and does not implement every Bash feature.

## Credits and resources

Created as part of the 42 curriculum by **rspinell and xiribar**. The collaborative source is also available at [Xabieriribar/minishell](https://github.com/Xabieriribar/minishell).

The original project documentation records AI assistance for parser discussions, quote/expansion debugging, and utility/Makefile scaffolding, with review and refactoring by the authors.

- [GNU Bash reference manual](https://www.gnu.org/software/bash/manual/)
- Unix manual pages for `fork`, `execve`, `pipe`, `dup2`, and `waitpid`

## Build cleanup

Use `make clean` to remove object files, `make fclean` to remove build products, and `make re` to rebuild.
