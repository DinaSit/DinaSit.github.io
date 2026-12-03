---
title: "Linux System Administration with Selectel Academy"
date: 2026-11-22
summary: "A three-stage course on running a Linux server, from the command line and file permissions to network troubleshooting and running Nginx in a container."
links:
  - type: site
    url: https://study.selectel.ru/admincourse
tags:
  - Linux
  - System administration
  - Selectel
  - Podman
---

In June 2026, I completed Selectel Academy’s course *Linux System Administration from Scratch*. One exercise captured what the job involves. When a website fails to load, I can check whether its hostname resolves, whether the server is listening on the expected port, whether the service is running, and whether the request appears in the logs. Each check narrows down where the problem could be.

<!--more-->

## Stage 1. The command line, files, and directories

I started by learning which tool to reach for when a server runs short of resources. I used `htop` to find the process using the most memory, `df` to spot a filesystem that was nearly full, and `du` to identify the directories taking up that space.

In the log archiving exercise, I brought several commands together into a scheduled job. The task was to collect the logs, give the archive a dated filename, and schedule the job with cron. I also had to account for a second run on the same day, when an archive with that name might already exist.

## Stage 2. Users, permissions, and processes

I explored how permissions work in a shared directory. Users with write access can create their own files there. Setting the sticky bit lets them share the directory while preventing ordinary users from deleting one another’s files. A named access control list (ACL) entry can grant permissions to a particular user.

Working with systemd taught me to ask three separate questions about a service. Is it running now? Is it enabled to start at boot? Will it restart after a crash? The service status answers the first question, its relationship to the boot target answers the second, and the restart policy in the unit file answers the third.

## Stage 3. Networking, logs, and containers

I traced a request from the hostname to the web server. A DNS lookup gives me the host’s address, a list of listening sockets shows which ports are open for connections, and an HTTP request tests the web server itself. Running Nginx with Podman adds one more step. With the port mapping `8080:80`, the client connects to port 8080 on the host and Nginx receives the request on port 80 inside the container.

For the logging exercises, I selected entries for a particular service and time interval, grouped them by address, and saved the results. A SHA-256 checksum gave me a way to check later whether that saved file had changed.

## Course outcome

I completed the final test and put together reports for all three stages. They include the assignments, explanations for the quiz answers, and the results of the topic quizzes.

[Selectel Academy certificate (PDF, in Russian)](https://dinasit.github.io/projects/selectel-linux/Selectel2026.pdf) · [Reports and slides for all three stages (in Russian)](https://github.com/DinaSit/2026-2-study-os2/releases/tag/external-course-v1.0)
