z-push-top is a "top like" tool that shows the actions currently running on the server where it is executed.

If Z-Push is installed via the packages or the tools are linked during the installation, it can be called via `z-push-top` as root from the command line. Otherwise call it from the Z-Push base directory using `./z-push-top.php`.

On busy systems the data collection for z-push-top can be turned off, see [Disable TopCollector](https://github.com/Z-Hub/Z-Push/wiki/Hidden-configuration-parameters#disable-topcollector).

# Starting z-push-top

In 2.7, z-push-top takes no arguments.

> **develop (not in 2.7):** z-push-top accepts arguments to start in a specific way. `-h` or `--help` prints them.
>
> ```
> Usage:      z-push-top.php  [[wide|dark|light|10]..]
>
>   wide      Tries not to truncate data. Automatically done if more than 180 columns available.
>   dark      Use dark colour mode.
>   light     Use light colour mode. Default.
>   10        Lists terminated connections for 10 seconds. Any other number can be used.
> ```

# Actions

While z-push-top is running, type one of these actions and press Enter. `h` or `help` shows the same list inside z-push-top.

| Action | Comment |
|---|---|
| `h` or `help` | Displays this information. |
| `q`, `quit` or `:q` | Exits z-push-top. |
| `w` or `wide` | Tries not to truncate data. Automatically done if more than 180 columns available. |
| `f:VAL` or `filter:VAL` | Only display connections which contain VAL. This value is case-insensitive. |
| `f:` or `filter:` | Without a search word: resets the filter. |
| `l:STR` or `log:STR` | Issues `less +G` on the logfile, after grepping on the optional STR. |
| `t:STR` or `tail:STR` | Issues `tail -f` on the logfile, grepping for optional STR. |
| `e:STR` or `error:STR` | Issues `tail -f` on the error logfile, grepping for optional STR. |
| `c` or `color` | **develop (not in 2.7):** Toggles between light and dark colour mode. |
| `r` or `reset` | Resets 'wide' or 'filter'. |
| `o:` or `option:` | Sets display options, see below. |

Display options for `o:`:

| Option | Comment |
|---|---|
| `p` or `push` | Lists/does not list active and open push connections. |
| `a` or `action` | Lists only active connections. |
| `u` or `unknown` | Lists only unknown connections. |
| `10` or `20` | Lists terminated connections for 10 or 20 seconds. Any other number can be used. |
| `d` or `default` | Uses default options. |

# Color Scheme

Every line fits a color scheme.

| Color | Meaning |
|---|---|
| Bold white | The process has been active in the last 2 seconds. |
| White | The process has been active in the last 6 seconds. |
| Red | There has been no feedback from the process in the last 7 seconds. |
| Gray | The process was finished. |

Every line transitions between the colors. When something was logged to z-push-top (the "additional information" is generally updated) the process is shown in bold white. Shortly after (1 second later) it becomes plain white and stays that way, up to more 6 seconds ago if no other update occurs. After these 6 seconds the process becomes red. This could happen e.g. when streaming a large attachment or email to a mobile with a low bandwidth connection. This could take up to several minutes. Normally these connections become white again or gray after this job is done. When a process is red the last "additional information" part gives a clue what the process did/was doing last. Connections that stay red for a longer period of time indicate that there is a problem. An unexpected error could have been occurred. You could check for your process list still contains the PID, if perhaps the CPU load is unusually high (for a longer period of time) or if there are any log entries in the Z-Push or Apache (error) log.

> **develop (not in 2.7):** the scheme above is the light colour mode. The dark mode (`dark` argument or the `c` action) uses colours that are easier to read on a dark terminal background.
