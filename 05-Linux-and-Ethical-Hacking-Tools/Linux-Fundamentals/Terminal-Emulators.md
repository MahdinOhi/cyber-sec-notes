---
title: Terminal Emulators
aliases:
  - Terminal Emulator
  - Pseudo-Terminal
  - PTY
tags:
  - linux
  - shell
  - terminal
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Terminal Emulators

> [!info]+ Key idea
>
> A terminal emulator is a program that draws a text screen in a graphical window and communicates with a shell through a pseudo-terminal. It is not the shell itself: the emulator handles display and input, while the shell interprets commands, and the kernel provides the pseudo-terminal device that connects them.

## Introduction and purpose

Modern desktop Linux users rarely see a physical terminal, but the interface they type into is a simulation of one. Historical terminals were physical devices with a keyboard and screen that communicated with a computer over a serial line. They sent bytes for each keypress and displayed bytes received from the computer, interpreting control sequences to move the cursor or change attributes. A terminal emulator reproduces that behaviour in software, usually inside a graphical window.

Understanding what a terminal emulator is separates three components that are often conflated. The emulator displays text and sends keystrokes. A pseudo-terminal, or PTY, is a kernel device pair that carries bytes between the emulator and the shell. The shell reads those bytes as commands and starts programs. Confusing these layers leads to statements such as "the terminal runs commands", when in fact the shell does.

Terminal emulators matter in security work because nearly all command-line tooling is used through them. They also matter operationally: SSH sessions, serial consoles, and terminal multiplexers all create or manage pseudo-terminals, and their behaviour affects job control, signal delivery, and how programs detect whether they are talking to a terminal.

This note connects to [[Shells]], [[Login-Shells]], [[Job-Control]], [[Signals-Linux-Job]], and [[Command-Execution]].

## From physical terminals to pseudo-terminals

A physical terminal connected to a computer through a serial port presented itself as a character device. The kernel's terminal driver handled line editing, echo, and signal generation such as turning Ctrl-C into SIGINT. Programs could query the terminal's capabilities and write control sequences to move the cursor.

A pseudo-terminal is a pair of virtual devices: a master and a slave. A terminal emulator or SSH daemon holds the master side, while a shell or interactive program attaches to the slave side, which appears as `/dev/pts/N`. Bytes written to the master appear as input on the slave, and output written to the slave appears on the master. The kernel's terminal driver sits between them, providing the same line discipline as a physical terminal.

When you open a terminal emulator, it typically forks a child process, calls `setsid` to create a new session, opens a new PTY pair, makes the slave the child's standard input, output, and error, and then execs the user's shell. This arrangement is why the shell believes it is attached to a terminal, enabling job control and interactive prompts. The same mechanism is used by SSH when a remote session requests a pseudo-terminal.

You can observe the PTY assigned to your current session:

```bash
tty
```

Illustrative output:

```text
/dev/pts/0
```

If the command prints `not a tty`, the process is running without a controlling terminal, which is common for cron jobs and pipelines.

## Terminal types and escape sequences

Terminals are described by a type name such as `xterm`, `xterm-256color`, or `linux`. The type determines which control sequences the terminal understands and is stored in the `TERM` environment variable:

```bash
echo "$TERM"
```

Illustrative output:

```text
xterm-256color
```

Programs use a database called terminfo to look up the correct sequences for the current terminal type. This is how full-screen programs such as `less`, `vim`, and `top` can move the cursor, clear regions of the screen, and use colours without knowing which emulator is in use. The `infocmp` command displays the current terminfo entry.

Escape sequences begin with the escape character, often written as `ESC` or `\033`, followed by a control sequence. For example, `\033[31m` sets red foreground colour on most terminals, and `\033[2J` clears the screen. Applications that write these sequences directly must respect the terminal type; otherwise they produce gibberish on terminals that do not support them. The `tput` command provides a portable way to obtain sequences from terminfo:

```bash
tput setaf 1
tput sgr0
```

The first emits the sequence for red text, and the second resets attributes.

A practical security concern is that terminals interpret control sequences received from untrusted output. Writing raw binary data or malicious escape sequences to a terminal can manipulate the display, clear screens, or in some cases exploit bugs in the emulator. This is why tools such as `less` use a safe display path and why pasting untrusted text into a terminal is risky. Terminal emulators have had vulnerabilities in their parsing code, so keeping them patched matters.

## Practical: working with terminals

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

List processes attached to terminals:

```bash
ps -eo pid,tty,comm | head -20
```

The `TTY` column shows the controlling terminal, or `?` for daemons with none.

See which terminals are in use:

```bash
who
```

Illustrative output:

```text
alice    pts/0        2026-11-24 09:12 (192.168.56.10)
```

Show terminal-related environment:

```bash
env | grep -E '^(TERM|TTY|COLORTERM)='
```

Check terminal capabilities:

```bash
tput cols
tput lines
```

These report the current width and height in columns and lines, which scripts use to format output.

Detect whether standard input is a terminal:

```bash
[ -t 0 ] && echo "stdin is a terminal" || echo "stdin is not a terminal"
```

The `-t` test is available in POSIX shells and is widely used to decide whether to enable colours or interactive prompts. Many programs also check this, which is why output looks different when piped.

Open a second terminal on the same machine and compare the `tty` output. Each emulator instance gets a different `/dev/pts/N` device, while an SSH session also gets one. A program that opens `/dev/tty` accesses the controlling terminal of its process regardless of where standard input is redirected, which is how `sudo` can prompt for a password even when input is redirected.

## Common terminal emulators

| Emulator | Notes |
|---|---|
| GNOME Terminal | Default on GNOME desktops, uses VTE |
| Konsole | Default on KDE Plasma, supports split views |
| xterm | Classic X11 emulator, highly configurable, minimal dependencies |
| xfce4-terminal | Lightweight emulator for XFCE |
| Alacritty | GPU-accelerated, modern, uses VTE-compatible behaviour |
| Kitty | GPU-accelerated with advanced features and its own protocol |
| Windows Terminal | Modern Windows host with tabs and panes |
| Termux | Android environment providing a terminal and Linux userland |

Most desktop emulators use the VTE widget, which gives them similar behaviour. GPU-accelerated emulators prioritise speed and may implement extended protocols for images or advanced keyboard handling. On servers, the terminal is usually provided by SSH rather than a local emulator, while a serial console may be accessed through a program such as `minicom`.

Terminal multiplexers such as `tmux` and `screen` create a persistent session that can be detached and reattached. They sit between the emulator and the shell, managing their own pseudo-terminals. This is why a process started inside tmux survives disconnection and why the `tty` inside a multiplexer may be a different device from the emulator's.

## Security analysis

Terminals present several security considerations:

- An unattended unlocked terminal gives anyone physical access the user's session, which is why screen locking matters.
- Terminal emulators have had parsing vulnerabilities triggered by malicious escape sequences or unusual Unicode, so they should be kept updated.
- Output from untrusted files or network data can contain control sequences that manipulate the display or obscure what a user is seeing.
- Pasting text into a terminal can inject commands if the paste contains newlines, a risk known as clipboard hijacking in some attack scenarios.
- Shell history and scrollback buffers may contain sensitive commands or output, and scrollback is stored by the emulator rather than by the shell.
- An attacker who can write to a user's terminal device can inject text into their session, which is why terminal device permissions matter.

Detection and hygiene commands:

```bash
ls -l /dev/pts/
who
env | grep '^TERM='
```

Terminal devices should be owned by the logged-in user and not writable by others. Reviewing active sessions with `who` reveals unexpected logins. Keeping emulator packages patched addresses parsing vulnerabilities. When handling untrusted data, avoid writing it directly to the terminal; use a pager with safe handling or sanitise control characters first. [[Privilege-Escalation-Misconfigurations]] discusses how terminal access fits into broader attack paths.

## Advanced: signals, job control, and the foreground process group

The kernel associates a terminal with a session and a foreground process group. Only the foreground group may read from the terminal, and the terminal driver sends signals to that group in response to control keys. Ctrl-C generates SIGINT, Ctrl-Z generates SIGTSTP, and Ctrl-\ generates SIGQUIT. The shell, which is the session leader, manages which process group is in the foreground. This arrangement is what makes job control possible, as described in [[Job-Control]] and [[Signals-Linux-Job]].

When a background process tries to read from the terminal, it receives SIGTTIN and stops. When it tries to write, it may receive SIGTTOU depending on settings. These signals prevent background jobs from interfering with interactive work. Programs that need to continue after the terminal is closed use `nohup` or `setsid` to detach from the session and ignore SIGHUP, as explained in [[Background-Processes]].

The controlling terminal is also relevant to `sudo`. By default, sudo reads the password from `/dev/tty` rather than standard input, which prevents a program from piping a password into it. This is a deliberate security choice; configurations that disable it, such as removing `requiretty` semantics where they existed, change the threat model.

A final advanced detail is the difference between a login and non-login shell session at the terminal level. A graphical terminal emulator usually starts a non-login interactive shell, so it reads rc files rather than profile files. A virtual console login starts a login shell, so it reads profile files. This is why environment variables may differ between a GUI terminal and a console login, a frequent source of confusion that ties back to [[Login-Shells]].

## Common mistakes and misconceptions

Saying "the terminal ran the command" is imprecise; the shell interprets and the kernel executes.

Confusing `TERM` with the emulator itself is wrong; `TERM` is a name used to look up capabilities.

Assuming colours and interactive prompts appear when output is piped is wrong; programs detect whether they are attached to a terminal.

Believing closing a terminal always kills its programs is wrong; background jobs may survive depending on signals and session handling.

Writing untrusted binary data directly to a terminal can have unexpected and potentially dangerous effects.

## Terminal capabilities and their practical use

Terminfo describes what a terminal can do. The `tput` command queries it and emits the appropriate control sequences, which is more portable than hard-coding escape sequences. A few examples:

```bash
tput bold
echo "bold text"
tput sgr0
echo "normal text"
```

Illustrative output shows bold text followed by normal text on terminals that support it. When output is redirected to a file, the same sequences are written as bytes, which is why colour-enabled output can pollute logs. Many tools detect whether standard output is a terminal and disable colour automatically; this is the `-t` test described earlier. [[Redirection]] explains how output is redirected.

The `TERM` variable should name a terminal type known to the system's terminfo database. Setting it incorrectly, for example to `xterm` when the emulator actually supports `xterm-256color`, disables features such as 256 colours. Setting it to a type the emulator does not understand produces display artifacts. When connecting through SSH from an unusual client, a mismatch may cause full-screen programs to behave badly.

```bash
infocmp "$TERM" | head -5
```

This displays the current terminfo entry and can be used to confirm that the type is recognised.

## Escape sequence safety

Terminal emulators interpret the bytes they receive, which means untrusted output is a potential attack surface. A malicious file can contain sequences that clear the screen, move the cursor, or change the title, creating a misleading display. In extreme cases, bugs in an emulator's parser have been exploited to execute code. The defences are to keep the emulator patched and to avoid displaying untrusted binary data directly.

To inspect a file safely, use tools that escape control characters:

```bash
cat -v suspicious.txt
```

Illustrative output:

```text
^[[31mred text^[[0m
```

The `^[[` notation represents an escape sequence. `cat -v` makes it visible rather than letting the terminal act on it. For a hex-level view, use `xxd`. The security discussion earlier in this note already noted that pasting untrusted text is risky; the same principle applies to output.

Scrollback buffers are another concern. They are stored by the emulator, not by the shell, and may contain sensitive commands or output long after the shell history was cleared. Emulators usually provide a setting to limit or disable scrollback, which is worth considering on shared machines. [[Shells]] notes that shell history is not trustworthy evidence; emulator scrollback is similarly under user control.

## Serial consoles and remote terminals

Not all terminals are graphical emulators. A serial console connects to a machine through a serial port, often for server management or embedded devices. Programs such as `minicom` or `screen /dev/ttyS0 115200` act as the terminal emulator in this case. The same PTY and terminfo concepts apply, but the connection is a physical serial line rather than a network or graphical session.

Cloud providers offer serial consoles through their management interfaces, which is a recovery path when SSH is broken. Because these consoles provide access independent of the guest's network configuration, they are powerful and must be protected by the provider's authentication controls. [[Root-User]] mentions that physical or hypervisor access defeats software controls; a serial console is one form of that access.

Network terminals such as Telnet transmit data in clear text and are therefore obsolete for remote administration. SSH replaced them by providing encryption while preserving the same terminal semantics. [[SSH-Authentication-Linux]] covers SSH. When a legacy device still requires Telnet, it should be isolated on a management network and accessed only from a lab.

## Diagnosing terminal problems

When a full-screen program looks wrong, check `TERM`, verify that terminfo knows the type, and try a different emulator. When a program behaves differently under a pipeline, check whether it detects a terminal with `-t`. When input is not reaching a program, check whether it is in a background process group receiving SIGTTIN, as described in [[Job-Control]].

The `stty` command reports and changes terminal settings:

```bash
stty -a
```

Illustrative output includes settings such as `icanon`, `echo`, and the control character bindings. A program that puts the terminal in raw mode and crashes can leave it in a strange state; `stty sane` restores reasonable defaults. This is a useful recovery command when a terminal stops echoing input or interpreting newlines correctly.
## Summary

A terminal emulator draws text and forwards keystrokes through a kernel pseudo-terminal to a shell. The PTY provides the terminal driver services that make job control and signals work, while terminfo and escape sequences let full-screen programs render output. Distinguishing emulator, PTY, and shell clarifies many behaviours, and keeping emulators patched and sessions locked addresses the main security concerns.

## References

- [pty(7) — Linux manual page](https://man7.org/linux/man-pages/man7/pty.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [tty(1) — Linux manual page](https://man7.org/linux/man-pages/man1/tty.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [terminfo(5) — Linux manual page](https://man7.org/linux/man-pages/man5/terminfo.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [tput(1) — Linux manual page](https://man7.org/linux/man-pages/man1/tput.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [VTE terminal emulator widget](https://wiki.gnome.org/Apps/Terminal/VTE) — GNOME project, current. Accessed 2026-11-25.
- [tmux documentation](https://github.com/tmux/tmux/wiki) — tmux project, current. Accessed 2026-11-25.
