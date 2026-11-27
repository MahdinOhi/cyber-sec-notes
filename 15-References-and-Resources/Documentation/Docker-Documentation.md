---
title: Docker Documentation
module: References and Resources
category: Platform Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - docker
  - containers
  - devops
url: https://docs.docker.com/
related_modules:
  - "02-System-Security"
  - "03-Network-Security"
  - "06-Operating-System-Security"
  - "14-Practical-Labs-and-CTFs"
  - "15-References-and-Resources"
---

# Docker Documentation

> [!info]+ Key idea
>
> The official Docker documentation explains how to build and run containers, define images, and manage multi-container applications. This note shows how to use it for safe, isolated lab work and where the security guidance lives.

> [!important]+ Containers share a kernel
>
> A container is not a virtual machine. Containers on the same host share the host kernel. The Docker documentation states the isolation model, and the kernel documentation in `[[Linux-Documentation]]` explains the underlying features.

## Introduction

Docker is a platform for building and running containers. A container packages an application and its dependencies into a unit that can run consistently across systems. The documentation at `docs.docker.com` was fetched successfully on 2026-11-27.

The site covers installation, getting started guides, a CLI reference, Dockerfile reference, Compose reference, Engine documentation, and security guidance. For a security learner, the most useful pages are the Dockerfile reference, the security page, and the network documentation. These explain how images are built, what isolation is provided, and how containers communicate.

Docker is common in cybersecurity labs. It lets a learner run a vulnerable application in an isolated environment. That convenience has a condition: use only images from trusted sources and keep lab containers off public networks.

## Reference record

| Field | Value |
|---|---|
| Official organization | Docker |
| Documentation name | Docker documentation |
| Official URL | https://docs.docker.com/ |
| Purpose | Document container build, runtime, networking, storage, Compose, and security |
| Main sections | Get started, guides, CLI reference, Dockerfile reference, Compose reference, Engine, security |
| Important technical topics | Images, containers, layers, namespaces, cgroups, networks, volumes, secrets, isolation |
| Version information | The site provides versioned paths and a current path; check the version that matches your Docker Engine |
| Target audience | Developers, system administrators, security lab builders |
| Recommended starting point | Get started guide, then the Dockerfile reference and security page |
| Related vault modules | `02-System-Security`, `03-Network-Security`, `06-Operating-System-Security`, `14-Practical-Labs-and-CTFs`, `15-References-and-Resources` |
| Known limitations | Documentation changes often; third-party images are not vetted by the docs; containers are not full virtual machines |
| Last verified | 2026-11-27 |

## Main sections

### Get started

The get started pages introduce images, containers, and the basic commands. A learner builds a small image and runs a container. The examples are designed for a local machine. Complete this section before using the reference material.

### Guides

Guides cover specific tasks such as networking, volumes, multi-container applications, and deployment. They are longer than the CLI reference and explain the reasoning behind a task.

### CLI reference

The CLI reference documents each command, its flags, and examples. Use it when a command behaves unexpectedly. A flag that looks harmless may change network exposure or restart behaviour.

### Dockerfile reference

The Dockerfile reference defines every instruction. It explains layers, build context, environment variables, and the difference between shell and exec forms. This is the most important page for secure image building.

### Compose reference

Compose defines multi-container applications in a file. The reference documents the file format and commands. A learner uses Compose to reproduce a lab with several services.

### Security and Engine documentation

The security page describes the isolation model and configuration options. Engine documentation explains daemon behaviour. Read both before exposing a container service beyond the local machine.

## Important technical topics

### Images and layers

An image is built from instructions. Each instruction creates a layer. The documentation explains how layers are cached and reused. A learner should understand that everything placed in a layer remains in the image history, even if a later instruction deletes it. Do not put secrets into image layers.

### Isolation

Containers rely on kernel namespaces and control groups. The Docker security page explains the isolation model at a product level. `[[Linux-Documentation]]` explains the kernel features. Together, the two sources prevent the common mistake of treating a container as a fully isolated machine.

### Networking

Docker networking documentation explains default networks, user-defined networks, and port publishing. A learner should keep lab services bound to the local machine and avoid publishing ports to all interfaces unless the lab requires it.

### Volumes and persistence

Volumes store data outside a container's writable layer. The documentation explains how to create and mount them. A learner should know where lab data is stored so it can be preserved or removed deliberately.

### Secrets and environment variables

The documentation describes how to provide configuration values to a container. Environment variables are convenient but visible in inspection output. Use synthetic values in every lab example. Do not put a real key into an image or a Compose file committed to version control.

```dockerfile
FROM alpine:3.20
RUN echo "synthetic lab file" > /tmp/lab.txt
CMD ["cat", "/tmp/lab.txt"]
```

This minimal Dockerfile uses a synthetic value and performs no network action. Its purpose is to show instruction structure. A real lab should pin an image you trust and review every instruction before building.

## Navigating the documentation

The following diagram shows a safe workflow from documentation to lab.

```mermaid
flowchart TD
  A["Need a lab environment"] --> B["Read the get started guide"]
  B --> C["Open the Dockerfile reference"]
  C --> D["Check the security page"]
  D --> E["Write a minimal Dockerfile"]
  E --> F["Build on the local machine"]
  F --> G["Run without publishing ports"]
  G --> H["Record image and version"]
```

The diagram includes a security check before building. It also avoids publishing ports by default. A learner can expand a lab later if isolation is verified.

A practical sequence for a learner building a first image looks like this. Read the get started page. Read the Dockerfile reference for `FROM`, `RUN`, and `CMD`. Check the security page for isolation notes. Write a small Dockerfile with synthetic content. Build it locally. Run it and observe the output.

```text
https://docs.docker.com/
https://docs.docker.com/reference/dockerfile/
https://docs.docker.com/engine/security/
```

These paths represent the documentation areas observed on the verification date. If a path redirects, record the final address.

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| Get started | Basic image and container workflow | First lab container |
| Dockerfile reference | Exact instruction behaviour | Building images |
| CLI reference | Commands and flags | Running and inspecting containers |
| Networking guide | Default and user-defined networks | Isolating lab services |
| Volumes guide | Persistent storage | Keeping lab data |
| Security page | Isolation model and options | Before exposing a service |
| Compose reference | Multi-container definition | Reproducible labs |

> [!warning]+ Authorized labs only
>
> Use containers for systems you own or for intentionally vulnerable lab images. Do not expose a vulnerable container to a public network. Stop and remove lab containers when the exercise ends.

## Practical example

A learner wants to confirm how a build layer handles a deleted file. Read the Dockerfile reference section on layers. Write a small Dockerfile that creates a synthetic file and then deletes it in a later instruction. Build the image locally. Inspect the image history. Record the observation. No output is fabricated because it depends on the build.

```text
1. Read the layer documentation
2. Write a synthetic Dockerfile
3. Build locally
4. Inspect the image history
5. Record the result
```

The lesson is practical: data written in an earlier layer remains in the image history. That is why secrets must never be placed in an image.

## Target audience and prerequisites

The get started guide suits learners familiar with a command line. The reference material suits people who have built at least one image. Security learners should know basic Linux process and network concepts before reading the isolation guidance.

## Reliability and limitations

Docker documentation is a primary source for Docker products. It changes often, so record the version and the date. The documentation does not vet third-party images. A learner must decide whether an image is trustworthy before running it.

Containers are not virtual machines. The isolation model depends on the host kernel. A vulnerable kernel affects every container on that host. This is why the kernel documentation is a companion source.

## Recommended starting point

Complete the get started guide. Then read the Dockerfile reference and the security page. Build one small image from synthetic content and run it locally. Record the image name and the Engine version. That exercise covers the core workflow and the main safety rule.

For orchestration, continue with `[[Kubernetes-Documentation]]`. For the underlying system features, read `[[Linux-Documentation]]`.

## Related vault notes

- [[Kubernetes-Documentation]] — orchestration for containers across hosts.
- [[Linux-Documentation]] — kernel features behind container isolation.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `14-Practical-Labs-and-CTFs/` as a folder reference rather than an Obsidian wiki link.

## Questions learners ask

Is a container a virtual machine? No. It shares the host kernel with other containers. Read the security page and the kernel documentation for the details.

Can I paste a real API key into a Dockerfile? No. It remains in the image history. Use environment variables or a secret mechanism and keep them out of committed files.

Which network mode should a lab use? Keep services on a local network unless the exercise needs otherwise. Do not publish a vulnerable service to all interfaces.

## Common mistakes

The first mistake is treating a container as a virtual machine. Containers share the host kernel. A kernel vulnerability affects every container on that host. The security page explains the model and `[[Linux-Documentation]]` explains the kernel features behind it.

The second mistake is placing secrets in a Dockerfile. Everything written in a layer remains in the image history. A later deletion does not remove it. Use environment variables or a secret mechanism and keep real values out of committed files.

The third mistake is publishing a lab port to all interfaces. A vulnerable practice application exposed to a network can be reached by others. Keep services bound to the local machine unless the exercise requires otherwise.

The fourth mistake is copying an image without checking its source. The documentation does not vet third-party images. Use images you built or images from a trusted publisher. Record the image name and version in your lab notes.

## Practice plan

A learner can build a steady routine from the documentation. Read one get started page. Open the matching Dockerfile reference. Build a small image from synthetic content. Run it locally. Inspect the image history. Record the Engine version.

For security study, use this order. Start with image layers and what they contain. Move to isolation and the security page. Then read the networking guide. Finish with volumes and secret handling. Each topic builds on the previous one.

For orchestration, continue with `[[Kubernetes-Documentation]]`. The container concepts in this note are prerequisites for the cluster concepts there. A learner who understands an image and a container can understand a pod much faster.

Stop and remove lab containers when the exercise ends. Keep an inventory of images you built. Delete unused images to avoid accumulating forgotten lab artifacts.

## Deep dive: the four areas that matter most

### Image layers in detail

The Dockerfile reference explains that each instruction creates a layer. Layers are cached. A change early in a file invalidates the cache for later instructions. A learner who understands this can build smaller and faster images. More importantly, a layer keeps everything written to it. A file created and then deleted remains in the image history. This is why secrets must never be placed in a build instruction.

The documentation explains the build context. The build context is the set of files sent to the builder. A large context slows a build and can include files you did not intend to send. A learner should keep a small context and review it before building.

### The isolation boundary

The security page describes containers as isolated processes with their own filesystems and networks. It also states that they share the host kernel. That boundary is the key fact. A container escape affects the host. A kernel vulnerability affects all containers. The kernel documentation in `[[Linux-Documentation]]` explains namespaces and control groups, which implement the boundary.

A learner should not describe a container as a lightweight virtual machine. The analogy is convenient but misleading. It hides the shared kernel.

### Networking in a lab

The networking guide explains default networks and user-defined networks. Containers attached to the same user-defined network can reach each other by name. Publishing a port exposes a service to the host and potentially beyond. The documentation states the difference.

A safe lab uses a user-defined network and avoids publishing ports unless needed. A learner can test connectivity between two containers and record the result. This exercise teaches the network model without external exposure.

### A documentation workflow

A repeatable workflow uses four steps. Read the relevant guide. Check the option in the CLI reference. Apply one change locally. Verify the result with an inspection command. Record the Engine version and the command used.

This workflow works for images, networks, volumes, and Compose files. It turns a large documentation site into a set of small, verifiable actions.

## Verification record

The documentation root was reached on 2026-11-27. No Engine version is asserted in this note. Docker publishes versioned documentation paths, and a learner should select the path that matches the installed Engine.

Verification here means the official address was reached. It does not mean every reference page was rechecked. A learner who needs exact instruction syntax should open the Dockerfile reference for their version.

The documentation describes Docker products. It does not vet third-party images, and it does not replace operating system documentation. Container isolation depends on the host kernel, which is documented in `[[Linux-Documentation]]`.

For orchestration across several hosts, use `[[Kubernetes-Documentation]]`. The concepts in this note are prerequisites for that material.

## Scope and limitations

The documentation describes the platform. It does not certify an image as safe. A learner must decide whether an image is trustworthy before running it. Read the image source, the tags, and the instructions in the Dockerfile when they are available.

The documentation also does not replace system administration knowledge. Container behaviour depends on the host kernel, storage driver, and network configuration. Those subjects belong in `[[Linux-Documentation]]` and in the platform notes for the host operating system.

Some commands require elevated privileges. The documentation states when this is the case. A learner should understand the privilege before granting it. Running a container as root inside the container is a separate decision from running the Docker daemon as root on the host.

Finally, the documentation changes with each release. A note that records only a command is less useful than one that records the command, the Engine version, and the date. That habit makes later review possible and prevents silent drift.

## References

- [Docker documentation](https://docs.docker.com/) — Docker. Accessed 2026-11-27.
