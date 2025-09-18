# Java - sample CLI
A samll CLI sample using picocli.

## Feature
- Picocli-based CLI with subcommands

## CLI usage
This project exposes a parent command with two subcommands: `hello` and `goodbye`. The parent takes one positional parameter, the user name.

General help :
~~~
Usage: java-intellij-idea-and-maven-1.0-SNAPSHOT.jar [-hV] <name> [COMMAND]
A small CLI with subcommands to demonstrate picocli.
      <name>      The name of the user.
                    Default: World
  -h, --help      Show this help message and exit.
  -V, --version   Print version information and exit.
~~~