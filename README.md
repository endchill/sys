# sys

This script simplifies common `systemctl` interactions by providing shorter aliases for frequent commands and flags.

## Installation

You can just add it to a directory in `$PATH` environment variable, `$HOME/.local/bin/` is recommended

## Usage

```console
$ sys [options] <command> [args]
```

### Options

- `-h`, `--help`  Returns this message
- `-u`, `--user`  Operate at user level
- `-n`, `--now`   Apply immediately (with enable/disable)

### Commands

- `st`  Start service(s)
- `rt`  Restart service(s)
- `rd`  Reload service(s)
- `sp`  Stop service(s)
- `kl`  Kill service(s)
- `ss`  Status service(s)
- `en`  Enable service(s)
- `di`  Disable service(s)
- `dr`  Daemon reload systemd

### Examples

**Start a system service:**
```console
$ sys st nginx
```

**Enable a system service and start it immediately:**
```console
$ sys -n en docker
```

**Reload a user service:**
```console
$ sys -u rd pw-loudcompd
```

**Daemon reload:**
```console
$ sys rd
```
