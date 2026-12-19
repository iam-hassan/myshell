# myshell

![C](https://img.shields.io/badge/C-11-00599C?logo=c&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20WSL-FCC624?logo=linux&logoColor=black)

A small Unix-style shell written from scratch in C. It parses a command line, runs built-ins in-process, launches external programs with `fork`/`exec`, and wires up pipes, redirection, background jobs, history, and signal handling.

## Features

- **Built-ins:** `cd`, `pwd`, `mkdir`, `touch`, `history`, `jobs`, `fg`, `bg`, `exit`
- **External programs** resolved with `PATH` lookup and executed with `fork` + `execvp`
- **Pipelines:** `cmd1 | cmd2 | cmd3`
- **Redirection:** `>`, `>>`, and `<`
- **Quoting and escapes:** single quotes, double quotes, and backslash escapes
- **Job control:** run with `&`, list with `jobs`, bring to foreground with `fg <id>`, continue with `bg <id>`
- **Command history** kept for the session
- **Signal handling:** `Ctrl+C` interrupts the foreground child, `Ctrl+Z` suspends it without killing the shell

## Build

Requires `gcc` and `make` on Linux, WSL, or macOS.

```sh
make
```

## Run

```sh
./myshell
```

## Example session

```sh
ls -l
mkdir testdir
echo "Hello World" > out.txt
cat < out.txt
ls | grep src
sleep 10 &
jobs
fg 1
exit
```

## How it works

1. **Read** — prints a prompt and reads one line with `fgets`.
2. **Parse** — tokenises the line into a pipeline of stages, respecting quotes and escapes.
3. **Prepare redirections** — opens files and replaces `stdin`/`stdout` in the child before `exec`.
4. **Execute** — built-ins run in the shell process (or forked when part of a pipeline); external commands run as children.
5. **Wait or background** — foreground jobs are waited on in the foreground process group; background jobs are tracked in a job table for `jobs`/`fg`/`bg`.

## Project structure

```text
myshell/
├── Makefile
└── src/
    └── myshell.c   # parser, built-ins, execution, job control
```

## Notes

- Written for a Linux/WSL environment; Windows `cmd.exe` does not provide POSIX `fork`, signals, or job control.
- Manual testing is done with the commands in the example session above.
