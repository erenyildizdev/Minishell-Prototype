*This project has been created as part of the 42 curriculum by eryildiz, kgulfida, amayuk.*

# Minishell Prototype

Minishell Prototype is an earlier, incomplete iteration of a 42 School Common Core shell project in C. Its parser reads a line, splits it into command groups and words, and transforms those words before displaying the parsed arguments.

## Description

Minishell explores how an interactive command line becomes structured data. The source uses quote state to detect command and word boundaries, copies the launch environment into a linked list, and applies expansion and redirection recognition as separate passes. The build selects the parser and three exact-match built-in branches. Execution and signal handling remain in drafts outside the build.

The checked-in build has a source-level blocker. `main.c` and `exit.c` access `t_cmd.args`, which the current header does not declare. [main.c](main.c) · [exit.c](exit.c) · [minishell.h](minishell.h)

## Features

- A `minishell>` prompt and a call to Readline history for each returned line.
- A two-pass split that recognizes unquoted pipes and spaces.
- A linked list copied from the launch environment.
- Redirection metadata and debug output for each parsed command group.
- Source paths for three exact-match built-ins.

## Technical Architecture

`main` accepts no extra command-line arguments, allocates a `t_cmd`, and parses the supplied environment. `shell_loop` submits each Readline result to history and calls `cmd_check`. After the parser prints its command groups, the loop compares the original line against the three built-ins. For iterations that continue, it frees the input line and returns to the prompt. [Startup and loop](main.c) · [Parser orchestration](command.c)

```mermaid
flowchart TD
    A["Initialize command state and copy the environment"] --> B["Readline prompt and history"]
    B --> C["Count quotes and split at unquoted pipes"]
    C --> D["Split each group at unquoted spaces"]
    D --> E["Attempt dollar expansion"]
    E --> F["Recognize redirections and edit word arrays"]
    F --> G["Attempt quote removal and print parsed arguments"]
    G --> H{"Compare the original input line"}
    H -->|"Exact exit"| I["Call ft_exit"]
    H -->|"Exact pwd or env"| J["Call the matching built-in"]
    H -->|"Other input"| K["Free the input line"]
    J --> K
    K --> B
```

## Command Processing

A delimiter marks a boundary only while the scan is outside quotes. `ft_split2` uses the same `ft_toggle_quote` helper in its count and copy passes. The state is zero outside quotes and otherwise holds the opening quote character. Only a matching quote closes that state. The first pass sizes the pointer array. The second copies each nonempty span and terminates the array with a null pointer. Passing `|` groups the line, and passing a literal space to the same splitter builds each group's word array. The copies retain the quotes for later passes. [split_func.c](split_func.c) · [command.c](command.c)

A source walkthrough for `echo 'a | b' | pwd` illustrates the representation. The final stage is debug output because the original input line does not match a built-in branch.

| Stage | Representation |
| --- | --- |
| Pipe split into `ncmd` | `["echo 'a \| b' ", " pwd"]` |
| Space split into `command` | `[["echo", "'a \| b'"], ["pwd"]]` |
| Quote removal for this simple token | `[["echo", "a \| b"], ["pwd"]]` |

`quote_count` runs before splitting and prints `error` for unclosed quotes. After expansion and redirection recognition, `choose_str` calls `swap_command` for words with quotes. [command.c](command.c) · [quote.c](quote.c)

## Data Structures

| Structure | Representation and use |
| --- | --- |
| `t_cmd` | Keeps the raw line in `cmd` for dispatch, splits it into group strings in `ncmd`, and stores their words in `command`. The nested, null-terminated arrays let later passes address a word directly as `command[group][word]`. Quote flags and scan indices live alongside those arrays. |
| `t_env` | A singly linked list of copied key and value strings. Appending preserves input order, and lookup returns the first matching node's value. The returned pointer refers to list-owned data. |
| `t_redirect` | Holds an operator type, command index, copied operand, and link fields. The command index ties the record to the group that was scanned. The parser constructs each record separately and does not attach it to a command. |

Structure definitions and function prototypes share a guarded header. [minishell.h](minishell.h) · [env.c](env.c) · [redirect.c](redirect.c)

## Built-in Commands

The three branches below are wired to exact raw-line comparisons after parsing. Variants such as `pwd -L` or `exit 7` do not reach those branches.

| Command | Source behavior | Effect on shell state |
| --- | --- | --- |
| `pwd` | Calls `getcwd`, prints the directory, and frees the returned string. On failure it calls `perror` and sets the internal `BUILTIN` marker. | Leaves the working directory unchanged. |
| `env` | Appends a fresh copy of the launch environment to the existing list, then prints the list. Repeating the command duplicates entries. | Grows the environment list. |
| `exit` | Calls `ft_exit` for an exact match. The helper attempts to use an argument field and defaults to status zero when no argument is supplied. | Terminates the shell if the branch can run. |

`echo`, `cd`, `export`, and `unset` have no built-in implementation in this checkout. [Dispatch](main.c) · [pwd](pwd.c) · [env](env.c) · [exit](exit.c)

## Environment and Expansion

`parse_env` splits each inherited `KEY=VALUE` entry at its first equals sign. `get_env_value` walks the resulting list and compares keys. In the expansion path, the helpers locate the first dollar sign, measure the key span, and combine the prefix and suffix with the looked-up value. If the key is absent, the deletion path joins the remaining spans. Replacement writes to the existing word slot, so spaces in a value do not create additional words. [Environment](env.c) · [Expansion helpers](dollar_handle_utils.c) · [String replacement](dollar_handle_utils2.c)

For example, a single-token input of `$DEMO` with a launch entry `DEMO=two words` follows the path that stores `two words` in one slot. With `echo $DEMO`, this scan stops at `echo` because the first word contains no dollar sign. The key scan accepts letters, digits, underscores, and spaces, and the quote checks cover only some contexts. [dollar.c](dollar.c) · [dollar_handle_utils3.c](dollar_handle_utils3.c)

## Process Execution and Pipelines

The unquoted pipe split creates command groups for inspection. The build does not connect those groups through file descriptors or launch child processes. [Parser](command.c) · [Build source list](Makefile)

`execve.c` contains disconnected drafts for standard-descriptor backup with `dup`, a `pipe` helper, `fork`, and an `execve` call. The lookup draft detects slashes and splits `PATH` on colons. It lacks directory search and permission checks, and the `execve` call passes a command-group array and a linked list in place of `argv` and `envp`. The draft has no complete pipe wiring, descriptor restoration, child reaping, or wait-status collection. `arg_check.c` contains an unfinished attempt to extract commands and arguments. Both files are excluded from the Makefile. [Execution draft](execve.c) · [Argument extraction draft](arg_check.c)

## Redirection and Heredoc

`redirect` uses separate quote flags to find candidate operators outside quotes. The next scan gives two-character operators priority at the inspected position. A standalone operator takes its operand from the next word, while an attached operator takes it from the token's suffix. The code copies the operand and command index into a record before editing the word array. For example, `pwd > capture.txt` produces metadata for `capture.txt` and rewrites the word array to `["pwd", "", ""]`. The original line still controls built-in dispatch. [redirect.c](redirect.c)

| Operator | Recognized type | Runtime plumbing |
| --- | --- | --- |
| `<` | `INPUT` | Input file opening and descriptor replacement are absent. |
| `>` | `OUTPUT` | Output creation and truncation are absent. |
| `>>` | `APPEND` | Append-mode opening is absent. |
| `<<` | `HEREDOC` | The operand is recognized. There is no delimiter-driven input collection or storage. |

## Signal Handling and Exit Status

| Context | Source finding |
| --- | --- |
| Interactive prompt | The loop does not call `set_signal`. Ctrl+D is an input EOF condition. The loop passes the Readline result into history and parsing without checking for `NULL` first. |
| Foreground command | Only the excluded draft contains child setup. Its `set_signal` child branch restores default `SIGINT` and `SIGQUIT` handling. There is no active wait-status update. |
| Heredoc | The excluded signal draft assigns `999` on `SIGINT` and calls `ioctl(TIOCSTI)` and Readline APIs. There is no active heredoc loop to consume that state. |

The excluded prompt handler attempts to redraw the line on `SIGINT`, sets `130`, and pairs with a branch that ignores `SIGQUIT`. The handler calls Readline routines whose async-signal safety is not established here. Those values are assignments in draft code. Launching with extra arguments takes the `EXIT_FAILURE` path, while unclosed quotes print a diagnostic without setting a shell exit status. [Signal draft](signals.c) · [Shared declaration](minishell.h) · [Active loop](main.c)

## Engineering Approach

`cmd_check` coordinates parser stages through one command structure. The delimiter scanner, environment storage, expansion helpers, and redirection classifier have separate interfaces. This separation lets word transformations use the existing group indices and environment list. [command.c](command.c) · [minishell.h](minishell.h)

- **Splitting cost.** The scanner's two traversals are linear in their input length. Each `ft_substr` call remeasures its source. For line length `L`, `P` pipe groups, and `T` words, the two splitting tiers have an O(L × (1 + P + T)) upper bound. [split_func.c](split_func.c) · [libft/ft_substr.c](libft/ft_substr.c)
- **Lookup and transformation cost.** Building a list of `E` entries by walking to the tail on each append takes O(E²) node traversals. A lookup can visit all `E` nodes in the initial list. Each expansion trigger can rescan all command words, and string replacement allocates and copies its prefix and suffix. [env.c](env.c) · [dollar.c](dollar.c) · [dollar_handle_utils2.c](dollar_handle_utils2.c)

## Function Reference

| Function | Responsibility |
| --- | --- |
| `int main(int ac, char **av, char **env)` | Validates launch arguments and creates the initial state. [main.c](main.c) |
| `void shell_loop(t_cmd *str, char **env, t_env *env_list)` | Reads input, invokes the parser, and selects an exact-match built-in. [main.c](main.c) |
| `void cmd_check(t_cmd *str, t_env *env_list)` | Coordinates the parser stages and prints command groups. [command.c](command.c) |
| `void quote_count(t_cmd *str)` | Tracks quoting and prints a diagnostic for unclosed quotes. [command.c](command.c) |
| `char **ft_split2(char const *s, char c)` | Splits at an unquoted delimiter and preserves the quoted text. [split_func.c](split_func.c) |
| `void ft_split_space(t_cmd *str)` | Converts the pipe-group strings into command word arrays. [command.c](command.c) |
| `void handle_dollar(t_cmd *str, t_env *env_list)` | Scans groups and triggers the partial expansion pass. [dollar.c](dollar.c) |
| `void choose_str(t_cmd *str)` | Rewrites words containing quotes through `swap_command`. [quote.c](quote.c) |
| `void redirect(t_cmd *str)` | Discovers redirection operators and edits the command words. [redirect.c](redirect.c) |
| `t_redirect *take_name_file(const char *s, int x, int loc)` | Allocates a record for a redirection operand, type, and group index. [redirect.c](redirect.c) |
| `void parse_env(char **envp, t_env **env_list)` | Copies environment entries into a linked list. [env.c](env.c) |
| `char *get_env_value(t_env *env_list, char *key)` | Returns the value of the first matching environment node. [env.c](env.c) |

## Project Structure

The root C files implement the shell. The three execution-related drafts are kept alongside the sources selected by Make.

```text
.
├── README.md
├── Makefile
├── minishell.h
├── main.c
├── command.c
├── split_func.c
├── quote.c
├── dollar.c
├── dollar_handle_utils.c
├── dollar_handle_utils2.c
├── dollar_handle_utils3.c
├── redirect.c
├── env.c
├── pwd.c
├── exit.c
├── utils.c
├── arg_check.c
├── execve.c
├── signals.c
├── libft/
└── lib/
    └── readline/
```

## Instructions

The root Makefile targets `minishell` with GCC and `-Wall -Wextra -Werror -fsanitize=address -g`. It compiles the listed Libft C files directly and links Readline and ncurses. The vendored Readline 8.2 archive and shared object contain x86-64 ELF code. The `.so` aliases are tracked as symbolic links. The `-I` flag appears only on the link command, so the current object builds depend on Readline headers being discoverable by the compiler. [Makefile](Makefile) · [Readline header](lib/readline/include/readline/readline.h)

The normal target is invoked with the following command in a compatible POSIX environment. The missing `t_cmd.args` member is a compile blocker in the current checkout, so the command is provided as the Makefile entry point.

```sh
make -j1
```

| Target | Effect |
| --- | --- |
| `all` or `minishell` | Requests the object build and executable link. |
| `clean` | Removes object files. |
| `fclean` | Removes object files and the executable. |
| `re` | Requests cleanup then a rebuild under serial Make. |
| `rclean` | Removes `lib/readline/`, which contains tracked files. |

The checked-in archive satisfies the Readline prerequisite. If it is missing, the Makefile recipe downloads and builds a new copy. The Makefile lists `push` as phony with no recipe and defines no bonus build.

## Design and Coding Constraints

The local subject requires C, the 42 Norm, a Makefile with the required targets and warning flags, and cleanup of project-owned allocations. The Makefile provides those named targets and flags. Its AddressSanitizer setting is a build option. This review did not run the instrumented executable. [Makefile](Makefile)

The subject's external function list includes Readline and memory allocation functions, and the subject permits Libft. The shell compiles Libft string helpers directly. Current direct calls to `strcmp`, `strlen`, and `atoi` fall outside the listed external functions. The subject also limits global state to one variable carrying a received signal number. The excluded handlers assign status markers to `g_globals_exit`, whose declaration has no definition in this checkout. [Makefile](Makefile) · [main.c](main.c) · [redirect.c](redirect.c) · [exit.c](exit.c) · [signals.c](signals.c)

The subject refers to the Norm without enumerating numeric limits for function length, parameters, locals, or function counts. Norminette was unavailable. The review therefore checked local structure and source examples without a compliance verdict.

## Usage Examples

The Makefile's intended executable is `./minishell`. The examples below describe source behavior at its prompt. They were not run.

| Input | Source path |
| --- | --- |
| `pwd` | Reaches the exact-match built-in and would print the current directory. |
| `echo 'a \| b' \| pwd` | Produces the two parsed command groups shown earlier and reaches only the debug output path. |
| `pwd > capture.txt` | Extracts and displays redirection metadata. No file is opened. |
| `exit` | Reaches the direct exit branch. |

## Testing and Verification

The project has no dedicated shell test suite. The review traced the selected source files, checked the build list against the header, inspected the local dependency format, and checked the documented parser example with the splitter's rules. The Windows environment lacked a compatible C/POSIX toolchain. Compilation, shell sessions, signal behavior, descriptor behavior, and memory checks were unverified. The engineering review also compared historical code changes and inspected how parser modules pass data and own allocations.

## Known Limitations

- External command execution, pipeline wiring, file redirection, and heredoc input are incomplete. Four required built-ins and the optional logical operators, grouping, and wildcard expansion are absent.
- EOF is unchecked. Unclosed quotes produce a diagnostic without aborting the parse. Mixed quoting and some quoted suffixes can produce malformed strings, and `$?` is absent.
- Missing redirection operands and expansion passes over words without a dollar sign can reach invalid pointer accesses. Command arrays, replaced words, and detached redirection records lack consistent cleanup. Repeated `env` calls append duplicate entries.

## Technical Skills Demonstrated

- **Pointer arithmetic and bounded copies.** `parse_env` subtracts the input pointer from the location of `=` to measure a key. `ft_strndup` allocates room for the span and terminator, copies the bytes with Libft's `ft_memcpy`, and appends `'\0'`. [env.c](env.c) · [utils.c](utils.c)
- **Linked-list manipulation.** `add_env_node` uses a pointer to the list head so the first insertion can update the caller's pointer. Later insertions relink the tail. `free_env_list` shows how to advance the cursor before releasing the current node and its strings. [env.c](env.c)
- **C interfaces and decomposition.** `ft_toggle_quote` is private to the splitter. Higher-level passes use declarations in `minishell.h`, and dollar-key discovery and string replacement are factored into separate helpers. [split_func.c](split_func.c) · [minishell.h](minishell.h) · [dollar_handle_utils2.c](dollar_handle_utils2.c)

## Resources

- [Startup and interactive loop](main.c)
- [Command processing](command.c) and [splitter](split_func.c)
- [Structures](minishell.h) and [build rules](Makefile)

AI assistance was used to review the local subject and source, draft this README and the command-processing diagram, and check the documentation against the checkout.

## Contributions

- **Eren Yıldız** introduced the nested command array and its per-group word builder, added the quote-removal pass, connected environment lookup to expansion, and developed the redirection classifier and operand extraction helpers. [command.c](command.c) · [quote.c](quote.c) · [env.c](env.c) · [redirect.c](redirect.c)
- **Kubra Nur Gulfidan** integrated quote-aware splitting at both delimiter stages and introduced the linked-list environment representation. [split_func.c](split_func.c) · [env.c](env.c)
- **Ayşenur Mayuk** added the original `exit` and `pwd` handlers and their dispatch paths. [exit.c](exit.c) · [pwd.c](pwd.c) · [main.c](main.c)

## Authors

- Eren Yıldız
- Kubra Nur Gulfidan
- Ayşenur Mayuk
