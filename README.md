# ansible role postgresql

Installs and configures a PostgreSQL server on Debian from the PostgreSQL repository (apt.postgresql.org).

## What it does

- Adds the PostgreSQL repository and its key and installs `postgresql-<version>` through the `apt` role. The package creates the cluster `<version>/main`.
- Writes two drop-in files to the cluster's `conf.d`, read after `postgresql.conf`, which stays as the package installed it: `50-autotuning.conf` with the memory settings derived from the memory given to PostgreSQL, and `60-postgresql.conf` with the other settings given a value. Settings left empty are left out, keeping the value of `postgresql.conf`.
- Writes `pg_hba.conf` from a list of rules; the default rules are the ones of the package.
- After a change, reloads the server, then has it read the files again: an error in them fails the run, and settings that only apply on start, such as `shared_buffers`, lead to a restart.
- Enables and starts the `postgresql` service with `postgresql_enabled` on; otherwise disables and stops it, which is the default.

## Requirements

- [`apt`](https://github.com/its-me/ansible.role.apt) role, found by its short name: next to this role in `roles/`, or in the same collection

## Variables

| Variable | Default | Description |
|---|---|---|
| `postgresql_enabled` | `false` | Enable and start the service and reload or restart it after a change; otherwise disable and stop it |
| `postgresql_version` | `19` | PostgreSQL major version |
| `postgresql_cluster` | `main` | Cluster name |
| `postgresql_packages` | `['postgresql-{{ postgresql_version }}']` | Packages to install from the PostgreSQL repository |
| `postgresql_repo` | `deb https://apt.postgresql.org/pub/repos/apt <release>-pgdg main` | Repository source line |
| `postgresql_repo_key` | `https://www.postgresql.org/media/keys/ACCC4CF8.asc` | Repository key |
| `postgresql_config_dir` | `/etc/postgresql/<version>/<cluster>` | Cluster configuration directory |
| `postgresql_autotuning_file` | `<config_dir>/conf.d/50-autotuning.conf` | Drop-in file for the settings derived from `postgresql_memory` |
| `postgresql_config_file` | `<config_dir>/conf.d/60-postgresql.conf` | Drop-in file for the other settings |
| `postgresql_hba_file` | `<config_dir>/pg_hba.conf` | Client authentication file |
| `postgresql_memory` | `all` | Memory dedicated to PostgreSQL, such as `4GB`, or `all` for the memory of the host, to derive the memory settings from |
| `postgresql_listen_addresses` | | `listen_addresses`, a string or a list joined with commas |
| `postgresql_max_connections` | | `max_connections`, also used to derive `work_mem` |
| `postgresql_hba` | package rules | `pg_hba.conf` rules |

### Settings

`postgresql_listen_addresses` and `postgresql_max_connections` set the settings of the same name in `postgresql_config_file`. Left empty (`null`), the default, they are left out, keeping the values of `postgresql.conf`. Values are written quoted, which PostgreSQL accepts for every type.

### Memory tuning

From `postgresql_memory`, the memory PostgreSQL may use, the role writes these settings to `postgresql_autotuning_file`. The default `all` takes the whole memory of the host (`ansible_facts['memtotal_mb']`), meant for a host that runs only PostgreSQL; elsewhere give its share, such as `4GB` or `512MB`:

| Setting | Derived value | With `4GB` |
|---|---|---|
| `shared_buffers` | 1/4 of the memory | `1024MB` |
| `effective_cache_size` | 3/4 of the memory | `3072MB` |
| `maintenance_work_mem` | 1/16 of the memory, at most `2GB` | `256MB` |
| `work_mem` | the other 3/4 of the memory, shared by 3 operations of each of `max_connections` (`postgresql_max_connections`, or 100 when empty), at least `64kB` | `10485kB` |

These settings have no variables of their own: they follow the memory given. With `postgresql_memory` empty (`null`) the file only has its header, and the values of `postgresql.conf` apply.

### Client authentication

Each item of `postgresql_hba` is one of:

- a rule with `type`, `database`, `user`, `address` (left out for `local`), `method` and optional `options`, written in the columns of the package's file;
- a string, written as comment lines: each line after `# `, an empty line as `#`;
- an empty string `''`, written as an empty line.

Nothing else is added between the items. The default writes the rules and comments of the package's `pg_hba.conf`, without its documentation header. The list replaces the whole file, so include the local rules when overriding it.

## Usage

```yaml
postgresql_listen_addresses: '*'
postgresql_memory: 8GB

postgresql_hba:
  - {type: local, database: all, user: postgres, method: peer}
  - {type: local, database: all, user: all, method: peer}
  - {type: host, database: all, user: all, address: 127.0.0.1/32, method: scram-sha-256}
  - ''
  - private network
  - {type: hostssl, database: app, user: app, address: 10.0.0.0/8, method: scram-sha-256}
```

## Tags

| Tag | Tasks |
|---|---|
| `postgresql` | All tasks |
| `packages` | Repository and package installation |
| `config` | Settings and client authentication |
| `service` | Service |

## Testing

The Molecule scenario in `molecule/default` installs and starts the server with the default settings and the service enabled in an unprivileged Debian container, then applies settings that need a restart, some derived from the memory given and new client authentication rules, checks that a second run changes nothing and verifies the package and the settings and rules of the running server:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
