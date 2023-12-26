# Docker

> rootless docker is not allow

## System requirement

Any system with `docker compose` and `cgroupv2`

## steps

```bash
$ git clone https://github.com/mdcpp/mdoj.git
$ git checkout tags/v0.0.1
$ cd mdoj/docker/production
$ sudo docker compose up
```

# Standalone

## System requirement

Support of namespaces: UTS, MOUNT, PID, IPC, NET, USER, CGROUPS

cgroupv2

linux kernel 5.14 or later

> recommand using CFS instead of EEVDF for better time deviation report

## steps

- Download migration and run
```bash
$ mkdir -p ~/mdoj-data/backend
$ git clone https://github.com/mdcpp/mdoj.git
$ git checkout tags/v0.0.1
$ cd mdoj/backend
$ sea-orm-cli migrate -u sqlite:////home/${whoami}/mdoj-data/backend/database/backend.sqlite?mode=rwc
```

- download judger and backend and frontend from github release
- generate judger config and start
```bash
$ pwd
  /home/eason/mdoj-data/judger
$ ./judger
  generating config.toml
$ ./judger
```

- generate backend config and start
```bash
$ pwd
  /home/eason/mdoj-data/backend
$ ./backend
  generating config.toml
$ ./backend
```

- start frontend
```bash
$ ./frontend
```

