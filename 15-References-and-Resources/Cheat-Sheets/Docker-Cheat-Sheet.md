---
title: Docker Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags: [cheat-sheet, docker, containers, devops, isolation]
url: https://docs.docker.com/
related_modules: ["14-Practical-Labs-and-CTFs", "06-Operating-System-Security", "02-System-Security"]
---

# Docker Cheat Sheet

> [!info]+ Key idea
>
> Docker packages an application and its dependencies into a container image. Containers share the host kernel. Use images from trusted sources and avoid privileged containers.

## 1. Topic and purpose

Docker is a platform for building and running containers. A container is an isolated process with its own file system view. An image is a read-only template. A container is a running instance of an image.

Containers are useful for labs. They let you start a vulnerable application in an isolated space and remove it afterwards. They are not a security boundary as strong as a virtual machine.

This cheat sheet covers the main commands and safe practices. All examples use local lab images.

## 2. Prerequisites

- Docker Engine or Docker Desktop installed.
- Access to the local Docker daemon.
- Basic Linux command knowledge.

## 3. Command summary

| Command | Syntax | Purpose |
|---|---|---|
| List containers | `docker ps` | Show running containers |
| List all | `docker ps -a` | Include stopped containers |
| Run | `docker run IMAGE` | Start a container |
| Detached run | `docker run -d IMAGE` | Run in background |
| Interactive run | `docker run -it IMAGE sh` | Open a shell |
| Name container | `--name NAME` | Give a container a name |
| Map port | `-p HOST:CONTAINER` | Publish a port |
| Mount volume | `-v HOST:CONTAINER` | Share a directory |
| Logs | `docker logs NAME` | Read container output |
| Execute | `docker exec -it NAME sh` | Run a command in a container |
| Stop | `docker stop NAME` | Stop a container |
| Remove | `docker rm NAME` | Delete a container |
| List images | `docker images` | Show local images |
| Build | `docker build -t NAME .` | Build an image |
| Compose | `docker compose up -d` | Start a multi-container lab |

Check `docker --help` for your version. Treat unchecked flags as `UNVERIFIED`.

## 4. Syntax and examples

```bash
# Run a synthetic local lab image with a published port.
docker run -d --name lab-web -p 8080:80 lab-local-web:1.0

# Open a shell inside the running container.
docker exec -it lab-web sh

# Read the container logs.
docker logs lab-web

# Stop and remove it.
docker stop lab-web
docker rm lab-web
```

```text
# Dockerfile for a synthetic lab service.
FROM alpine:3.20
RUN adduser -D labuser
USER labuser
COPY lab-service /usr/local/bin/lab-service
ENTRYPOINT ["/usr/local/bin/lab-service"]
```

The `FROM` line selects a base image. `RUN` executes a build step. `USER` switches to a non-root account. `COPY` adds files. `ENTRYPOINT` sets the main command.

## 5. Parameters explained

`-d` runs in the background. `-it` keeps stdin open and allocates a terminal. `-p` maps a host port to a container port. `-v` mounts a host path. `--name` gives a readable name.

A volume persists data beyond the container. A network lets containers talk. By default, a container can reach the internet. Lab exercises that do not need it should use an isolated network.

```yaml
# Compose file for a synthetic two-service lab.
services:
  web:
    image: lab-local-web:1.0
    ports:
      - "8080:80"
    networks:
      - labnet
  db:
    image: lab-local-db:1.0
    networks:
      - labnet
networks:
  labnet:
    driver: bridge
```

## 6. Practical examples in an authorized lab

### Example A: run and inspect

1. Run a local lab image with `-d`.
2. Confirm the port responds with `curl`.
3. Run `docker logs` and read the output.
4. Open a shell with `exec`.
5. Stop and remove the container.

### Example B: build an image

1. Create a directory with the Dockerfile above.
2. Add a synthetic script named `lab-service`.
3. Run `docker build -t lab-local-web:1.0 .`.
4. Run the image and confirm it starts.

### Example C: use a volume

```bash
docker run -d --name lab-vol \
  -v /labs/shared:/data:ro lab-local-web:1.0
```

The `:ro` suffix mounts the directory read-only. Use read-only mounts when the container only needs to read.

## 7. Output format and interpretation

`docker ps` prints a table with container id, image, command, status, ports, and names. `docker images` lists repository, tag, id, creation time, and size.

A status of `Exited` means the container stopped. Check logs for the reason. A port mapping of `0.0.0.0:8080->80/tcp` means the host port is reachable on all interfaces. Bind to `127.0.0.1` for lab-only services.

## 8. Common errors

| Error or symptom | Likely cause | Fix |
|---|---|---|
| Port already allocated | Another process uses the port | Choose another host port |
| No such image | Image not pulled or built | Check `docker images` |
| Permission denied | User not in docker group | Use proper lab rights |
| Container exits immediately | Main process ended | Check logs and entrypoint |
| Cannot connect to daemon | Docker service stopped | Start the service in the lab |
| Volume path not found | Host path missing | Create the directory |

## 9. Troubleshooting

Start with `docker ps -a` to see stopped containers. Read `docker logs` for errors. Confirm the image exists. Check port allocation with `docker ps`.

For build failures, read the failing Dockerfile step. Each `RUN` line creates a layer. Combine steps when you need a small image.

## 10. Security considerations

- Use images from trusted sources and pin tags.
- Run as a non-root user inside the container.
- Avoid `--privileged`.
- Do not mount the Docker socket into containers.
- Use read-only volumes where possible.
- Bind lab ports to `127.0.0.1`.
- Scan images for known issues.
- Remove unused images and containers.

## 11. Limitations

Containers share the host kernel. A kernel flaw can affect all containers. They are not a replacement for virtual machines. Persistence needs volumes. Networking requires planning. Rootless Docker reduces risk but is not available everywhere.

## 12. A repeatable learning workflow

1. Build a synthetic lab image.
2. Run it with a loopback port mapping.
3. Confirm the service responds.
4. Open a shell and inspect the user.
5. Add a read-only volume.
6. Read logs and stop the container.
7. Remove the container and image.

## 13. Key terms

An image is a read-only template. A container is a running instance. A layer is a step in an image build. A volume stores data outside the container. A network connects containers.

Entrypoint is the main command. A bind mount shares a host path. Rootless means the daemon runs as a normal user. Use these terms in a lab setup note.

## 14. Study questions

Question: What is the difference between an image and a container? Answer: An image is a template. A container is a running instance.

Question: Why avoid `--privileged`? Answer: It removes isolation and gives broad host access.

Question: What does `-p 8080:80` do? Answer: It maps host port 8080 to container port 80.

Question: Why run as non-root? Answer: It limits the impact of a process compromise.

Question: Why use a volume? Answer: It keeps data beyond the container lifetime.

## 15. Summary

Docker packages lab services into repeatable containers. Learn run, exec, logs, build, and compose. Bind lab ports to loopback and run as non-root. Avoid privileged mode and socket mounts. Clean up containers and images when the lab ends.

## 18. Common mistakes and how to avoid them

A learner often reads a cheat sheet too quickly. The Docker topic rewards slow reading. Write down what each command does before you run it. Predict the result. Then compare your prediction with the real result. That habit turns a list of steps into understanding.

- Mistake 1. Running commands without knowing the target. Write the lab scope first.
- Mistake 2. Copying a flag without reading its meaning. Look up every flag once.
- Mistake 3. Trusting tool output as proof. Verify a result with a second method.
- Mistake 4. Using real data in a practice exercise. Use synthetic values only.
- Mistake 5. Skipping the error section. Read the error before you change settings.
- Mistake 6. Forgetting to clean up. Remove lab files, containers, and sessions.
- Mistake 7. Ignoring version differences. Check the installed version before you script.
- Mistake 8. Treating the tool as the goal. The goal is to understand the underlying idea.

Each mistake has a simple fix. Slow down. Write notes. Use a lab you control. These habits apply to Docker and to every other tool in this vault.

## 19. Verifying your work in a lab

Use this checklist when you practise Docker. It keeps the exercise safe and repeatable.

1. Confirm the lab is isolated from production networks.
2. Write the scope in plain text and keep it beside you.
3. Check the tool version and record it.
4. Create synthetic input before you run a command.
5. Run the smallest useful example first.
6. Read the output line by line and explain each field.
7. Change one setting and observe the difference.
8. Force one error and read the message.
9. Record the command, the output, and your conclusion.
10. Delete temporary files and restore the lab to its starting state.

The tenth step matters as much as the first. A clean lab gives the same result next time. If you skip cleanup, a later exercise may fail for reasons you cannot see. Keep a short journal with a date, a command, and one sentence of interpretation.

## 20. Where this fits in the wider course

The Docker material connects to several other parts of the vault. The theory lives in `04-Cryptography/`, `07-Web-Security/`, or `11-Identity-and-Access-Management/` depending on the subject. The practical side connects to `08-Penetration-Testing/`, `09-Digital-Forensics/`, and `14-Practical-Labs-and-CTFs/`. Read the related note when a term in this cheat sheet is unclear. A cheat sheet is a quick reminder. It is not a full explanation.

Standards and reference material live in `15-References-and-Resources/Documentation/`. Use those notes when you need the exact wording of a specification. Use this cheat sheet when you need the command syntax at hand. Keeping the two roles separate makes both more useful.

## 21. Quick reference checklist

| Check | What to look for |
|---|---|
| Scope | Only lab targets are listed |
| Version | Tool version is recorded |
| Input | Synthetic data is used |
| Syntax | Flags match the installed version |
| Output | Every field is understood |
| Error | One failure case was tested |
| Cleanup | Files and sessions are removed |

Print this table or copy it into your lab journal. Tick each row before you finish a session. A missed row is usually the cause of a confusing result later.

## 22. Self-test questions

Question: What is the first thing to check before running a tool? Answer: Confirm the target is inside your lab scope.

Question: Why record the tool version? Answer: Flags and defaults change. A command from a guide may not match your installation.

Question: Why use synthetic data? Answer: It avoids exposing real credentials or personal information.

Question: What should you do with an unfamiliar flag? Answer: Read the help output and write down its meaning before using it.

Question: Why test a failure case? Answer: Error messages teach the limits of the tool and help you troubleshoot later.

Question: What makes a cheat sheet useful? Answer: It is short enough to scan and accurate enough to trust. Both come from verification.


## 23. Final practice notes

Keep a short record of each Docker exercise. Write the date, the lab target, the exact command, and one sentence explaining the result. This record becomes your own reference. It is more useful than a copied guide because it reflects what you actually observed.

When you return to a topic after several weeks, read your record before you read the cheat sheet. Try to predict the command from memory. Then check the table in this note. The gap between your prediction and the real command shows what needs review. Focus on that gap instead of rereading everything.

Share findings carefully. A lab report may contain addresses, file paths, or generated values. Remove anything that identifies a real system. Keep synthetic examples when you explain an idea to another learner. Accuracy and privacy both matter in security work.

Finally, remember that tools change. A flag that works today may be renamed. The official references at the end of this note are the source of truth. Recheck them when you upgrade software or when a command behaves differently from the example shown here.


## References

- [Docker Documentation](https://docs.docker.com/) — Docker. Accessed 2026-11-27.

Related vault paths: `14-Practical-Labs-and-CTFs/`, `06-Operating-System-Security/`, `15-References-and-Resources/Cheat-Sheets/Git-Cheat-Sheet.md`.
