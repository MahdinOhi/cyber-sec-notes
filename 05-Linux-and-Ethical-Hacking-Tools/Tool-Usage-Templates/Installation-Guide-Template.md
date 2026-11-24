---
title: Installation Guide Template
aliases:
  - Installation Guide Template
  - Tool Setup Template
tags:
  - template
  - installation
  - linux
  - ethical-hacking
type: template
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Installation Guide Template

> [!info]+ Key idea
> An installation guide takes a learner from a clean lab VM to a verified working tool, with prerequisites, exact commands, configuration, and a check that proves the install succeeded. This template provides that structure with realistic example text and an explicit rollback path.

> [!warning]+ Authorized scope
> Install tools only inside an authorized lab VM or an isolated container. Installation often needs root privileges and changes system state. Do not install offensive tooling on a machine you use for banking, work, or personal data, and never add an unverified third-party repository.

## 1. Purpose of this template

Installation looks trivial until it fails. A beginner who pastes a command from a forum may end up with an outdated package, a broken dependency, or a tool installed from an untrusted source. An installation guide removes guesswork by recording the supported platforms, the exact package names, the dependencies, the verification step, and the way to undo the change.

The guide also establishes a clean baseline for the rest of the textbook. When every note assumes Ubuntu 24.04 or Kali 2025.x with a stated tool version, a reader can reproduce the examples. This is especially important for security tools, where a major version change can rename options or move configuration files. The guide should state precisely which version the commands target and warn where other versions differ.

A good installation guide is short on narrative and long on verifiable steps. Each command is explained, its privileges are named, and its expected result is described. The guide ends with two things many tutorials forget: a rollback procedure and a list of what was not tested.

## 2. When to use this template

Use this template for the setup note of any tool in the domain, whether the tool arrives as a distribution package, a Python module, a Git checkout, or a compiled binary. Use it for a single tool or a tightly coupled group such as the Aircrack-ng suite. If a tool has several editions with different installation paths, such as Burp Suite Community and Professional, make one section per edition inside the same guide.

Do not use this template for a lab exercise that happens to include installation. That lab still uses [[Practical-Lab-Template]]. Do not use it for troubleshooting an existing install; that belongs in [[Troubleshooting-Guide-Template]]. The installation guide ends when verification passes and the environment is clean.

## 3. The template structure

The block below is a complete worked skeleton. It uses a Python based tool on Ubuntu 24.04 as the worked subject so the fields contain realistic text. Keep the headings and order, replace the concrete values, and do not leave a section empty.

```text
# Installing <Tool Name> on Ubuntu 24.04 and Kali 2025.x

> [!info]+ Key idea
> <One sentence naming the supported platforms and the installation method.>

> [!warning]+ Authorized use only
> Install inside a lab VM or container using official sources only.

## 1. Supported platforms
Operating systems: Ubuntu 24.04 LTS, Kali Linux 2025.x
Architectures: x86_64, ARM64 where officially supported
Tool version assumed: <version and release date>

## 2. Prerequisites
<A fresh VM with internet access during setup, at least 2 GB RAM, and a user
with sudo. Close other security tools that may hold the same port.>

## 3. Installation method overview
| Method | When to use | Source |
| Distribution package | Default choice | Official repository |
| Python package | Tools published on PyPI | Project documentation |
| Source build | Only when no package exists | Official repository |

## 4. Step-by-step installation
1. Update the package index
   sudo apt update
2. Install runtime dependencies
   sudo apt install python3 python3-pip git
3. Install the tool by the official method
   <exact command from official documentation>
4. Confirm the executable is on PATH
   which <tool>

## 5. Post-install configuration
<Config file path, which defaults to change in a lab, and which defaults to
leave alone. Example: keep shipped settings until a lab asks otherwise.>

## 6. Verification
<Run the tool with its version flag and check the output.>
<tool> --version
<Describe the expected result in words.>

## 7. Rollback
<Exact commands to remove the tool and any added repository.>
sudo apt remove <package-name>
sudo apt autoremove

## 8. Common installation errors
| Symptom | Cause | Fix |

## 9. What was not tested
<Name the platforms, architectures, or versions you did not verify.>

## References
<Five to ten primary sources with title, organisation, URL, version or date,
and the line Accessed 2026-11-25.>
```

## 4. How to fill each section

### 4.1 Supported platforms and prerequisites

Name the operating systems and architectures explicitly. The domain assumes Ubuntu 24.04 and Kali 2025.x, so treat those as the baseline and state any other platform as a variant. Write the exact tool version the note targets. Prerequisites include hardware, a sudo-capable user, network access during setup, and any conflicting service that must be stopped. A beginner will not think to check that another tool is using the same port, so say it here.

### 4.2 Installation method overview

Use a comparative table to show the available methods and when each is appropriate. The distribution package is almost always the default because it is signed, tracked, and removable. A Python package is appropriate when the project publishes one and documents it. A source build is a last resort and must link to the official instructions. Never point a reader at an untrusted installer script or a mirror you have not verified. Add a sentence explaining that root privileges are needed for system-wide packages but not for a user-local Python environment.

### 4.3 Step-by-step installation

Number the steps in the order they must happen. Each command gets a one-line explanation of purpose and privileges. Include the package index update before installation, because stale indexes are a common cause of "package not found." Include a PATH check at the end, because a successful install that is not on PATH still looks like failure to a beginner. If a step writes to a configuration directory, name the directory. If a step downloads data, name the source and say whether it is needed for offline labs.

### 4.4 Post-install configuration and verification

Configuration should be conservative. In a lab, shipped defaults are usually correct, and changing them before a learner understands the tool creates confusing results. State which settings you change and why, for example setting an output directory to a folder the user owns. Verification must be independent of installation. Running the tool with a version flag proves the executable starts and reports the expected release. A stronger check runs a harmless local command, such as listing the tool's help or analysing a generated test file. Always describe the expected result in words so the reader knows what success looks like.

### 4.5 Rollback, errors, and untested items

Rollback is what makes an installation safe to attempt. Give the exact removal commands and mention any repository or key that must also be removed. The error table lists realistic symptoms: command not found, permission denied, a missing shared library, a version conflict, and a build failure. For each, give a cause and a fix drawn from official documentation. The final section records what you did not test. Honesty here protects the reader and the reputation of the vault.

## 5. Worked example

The excerpt below shows the supported platforms, method table, and verification sections filled for a Python based tool. It is illustrative text written for this template and does not claim a live install was performed.

```text
## 1. Supported platforms
Operating systems: Ubuntu 24.04 LTS, Kali Linux 2025.x
Architectures: x86_64 and ARM64 where the upstream package supports them
Tool version assumed: the current release documented by the project at writing time

## 3. Installation method overview
| Method | When to use | Source |
| Distribution package | Default choice on Kali | Official repository |
| Python package | When the project publishes one on PyPI | Project documentation |
| Source build | Only when no package exists | Official repository |

## 6. Verification
python3 -m <module_name> --version
python3 -m pip show <package_name>
The first command prints the tool version. The second prints the installed
package metadata and confirms the interpreter that was used.
```

The example keeps the method table short and verifies the install in a way that does not touch a network target. That is appropriate for a setup note.

## 6. Common mistakes to avoid

A common mistake is recommending curl pipe bash from an unverified source. Use official repositories or documented package indexes instead. Another is forgetting to state privileges, so a reader tries a system install without sudo. A third is omitting rollback, which makes a learner afraid to experiment. A fourth is assuming every distribution has the same package name; Ubuntu and Kali sometimes differ. Finally, do not claim a version you did not check, and do not hide untested platforms.

## 7. Safety and ethics reminder

Installation changes system state and often requires root, so it belongs in a disposable lab VM. Add a snapshot reminder: take a snapshot before the first install and another after verification. Remind the reader that offensive tools are dual use and that possession is not permission to scan. Link to [[Command-Reference-Template]] for usage after setup and to [[Troubleshooting-Guide-Template]] when verification fails.

## Adapting installation steps to different delivery methods

A distribution package is the cleanest path because the package manager tracks files and can remove them later. Write that path first whenever it exists. A Python package is appropriate when the project publishes one and documents it, but the guide must name the interpreter and warn about mixing a system Python with a virtual environment. A source build is a last resort. If you must include one, link to the official build instructions, list the build tools by name, and explain why the package route was unavailable. Never tell a learner to run an installer script from an unverified source.

Some security tools have optional features that need extra setup, such as a GPU driver for password recovery or a capture driver for wireless work. Treat those as a separate optional section after the core install, so a learner who does not need them is not blocked. State clearly that the core verification still passes without the optional component. Where a licence or registration is required, describe the free tier accurately and do not imply that a paid feature is available in the community edition.

Virtual environments deserve a short paragraph because they make rollback easy. Explain that a virtual environment is a directory holding its own Python packages, and that deleting the directory removes those packages without touching the system interpreter. Give the creation and activation commands with their language identifiers. Remind the reader that the tool is only available while the environment is active, which is a common source of command not found errors.

## Pre-save validation checklist

Before saving, confirm that the guide names the operating system and the exact tool version it targets. Check that every privileged command is marked and that the reason for the privilege is explained. Verify that the installation source is official and that rollback removes everything the installation added. Check that verification is an independent command rather than a repeat of the install step. Confirm that untested platforms are listed honestly and that all reference entries end with Accessed 2026-11-25.

## References

- Ubuntu Packages — Canonical, current. https://packages.ubuntu.com/. Accessed 2026-11-25.
- Kali Linux Documentation — Offensive Security, current. https://www.kali.org/docs/. Accessed 2026-11-25.
- Python Packaging User Guide — Python Packaging Authority, current. https://packaging.python.org/. Accessed 2026-11-25.
- pip documentation — Python Software Foundation, current. https://pip.pypa.io/en/stable/. Accessed 2026-11-25.
- Nmap Installation Guide — Nmap Project, current. https://nmap.org/book/inst-general.html. Accessed 2026-11-25.
- Wireshark Download and Install — Wireshark Foundation, current. https://www.wireshark.org/download.html. Accessed 2026-11-25.
- Git Documentation — Git Project, current. https://git-scm.com/doc. Accessed 2026-11-25.
- Linux man-pages project — Linux Kernel Organization, current. https://www.kernel.org/doc/man-pages/. Accessed 2026-11-25.
