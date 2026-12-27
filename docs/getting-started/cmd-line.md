# Command Line

## Command Line Shortcuts

- `\\` to exit
- `TAB` to complete
- `Alt+Enter` to insert a new line
- `Ctrl-R` to search history
- `Ctrl-C` to interrupt
- `Ctrl-D` to exit
- `Ctrl-A` to move to beginning of line
- `Ctrl-E` to move to end of line
- `Ctrl-U` to clear line
- `Ctrl-W` to kill to beginning of word

## Command Line Options

The `chili` supports the following command line arguments:

| Argument      | Short | Type           | Default | Description                                                             |
| ------------- | ----- | -------------- | ------- | ----------------------------------------------------------------------- |
| `src`         |       | String         | None    | Optional fixed source file path (positional argument)                   |
| `--port`      | `-p`  | Integer        | 0       | Port to listen on                                                       |
| `--remote`    | `-r`  | Boolean        | false   | Listen on all interfaces (0.0.0.0) instead of localhost (127.0.0.1)     |
| `--users`     | `-u`  | String (multi) |         | List of allowed usernames, separated by space                           |
| `--log-level` | `-l`  | String         | "info"  | Log level (e.g., info, debug, warn, error)                              |
| `--dir`       | `-d`  | String         | ""      | Directory for log files                                                 |
| `--interval`  | `-i`  | Integer        | 0       | Job execution interval in milliseconds                                  |
| `--kwargs`    | `-k`  | String         | ""      | String of code; the returned value will be set to the variable `kwargs` |
| `--lazy`      | `-L`  | Boolean        | false   | Enable lazy evaluation mode                                             |
| `--memory`    | `-m`  | Float          | 0.0     | Memory limit in GB (0 for unlimited, at least 1 GB)                     |
| `--headless`  |       | Boolean        | false   | Skip the interactive REPL; run as headless daemon                       |
| `--version`   | `-V`  | -              | -       | Print version                                                           |
| `--pepper`    | `-P`  | -              | -       | Use pepper syntax                                                       |
| `--help`      | `-h`  | -              | -       | Print help message                                                      |

Headless mode requires a port from 1 to 65535 or a positive scheduler
interval in milliseconds. For example, `chili --headless --interval 250`
runs the scheduler with IPC disabled. With `--port 18000` the server reports
IPC readiness only after a successful bind. A busy port fails startup.

## Example Usage

=== "chili"

    ```sh
    chili script.chi --port 18000 --remote --users alice bob --log-level debug --dir /var/log/chili --interval 1000 --kwargs '{start_date: today(`)-7, end_date: today(`)}'
    ```

=== "pepper"

    ```sh
    chili --pepper script.pep --port 18000 --remote --users alice bob --log-level debug --dir /var/log/chili --interval 1000 --kwargs '{start_date: today[`]-7; end_date: today`}'
    ```
