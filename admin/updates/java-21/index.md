---
title: Java 21 Upgrade
layout: page
date: 2026-12-16 10:00 -0800
---

## Introduction

WISE-API now runs on Java 21 (upgraded from Java 17). This involved updating the Maven configuration, Docker images, and deployment scripts.

## Server Updates (Tomcat Deployments)

If your WISE production server runs on Tomcat, administrators will need to install Java 21 and update the `JAVA_HOME` environment variable in the Tomcat systemd service configuration.

### 1. Install Java 21

```bash
sudo apt update
sudo apt install openjdk-21-jdk-headless -y
```

### 2. Update `tomcat.service`

Open the Tomcat service file:

```bash
sudo vim /etc/systemd/system/tomcat.service
```

Update the `JAVA_HOME` line to point to Java 21:

```ini
Environment="JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64"
```

### 3. Reload Systemd and Restart Tomcat

```bash
sudo systemctl daemon-reload
sudo systemctl restart tomcat
```

## Relevant commits/PR's

- [WISE-API PR](https://github.com/WISE-Community/WISE-API/pull/378)
- [WISE-Docker-Dev commit](https://github.com/WISE-Community/WISE-Docker-Dev/commit/f07dcee599effbde0f7065a75533556d0effe599)
