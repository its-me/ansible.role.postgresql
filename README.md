# ansible role postgresql

Installs and configures a PostgreSQL server on Debian from the PostgreSQL repository (apt.postgresql.org).

## What it does

- Adds the PostgreSQL repository and its key and installs `postgresql-<version>` through the `apt` role. The package creates the cluster `<version>/main`.
- Writes the settings given a value to a drop-in file in the cluster's `conf.d`, read after `postgresql.conf`, which stays as the package installed it. Settings left empty are left out, keeping the value of `postgresql.conf`.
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
| `postgresql_config_file` | `<config_dir>/conf.d/ansible.conf` | Drop-in file for the settings |
| `postgresql_hba_file` | `<config_dir>/pg_hba.conf` | Client authentication file |
| `postgresql_settings` | `{}` | Other settings by name, written after the ones below |
| `postgresql_hba` | package rules | `pg_hba.conf` rules |

### Settings

Each of these sets the setting of the same name and is empty (`null`) by default:

| Group | Variables |
|---|---|
| Connections | `postgresql_listen_addresses`, `postgresql_port`, `postgresql_max_connections`, `postgresql_ssl`, `postgresql_ssl_cert_file`, `postgresql_ssl_key_file` |
| Memory | `postgresql_shared_buffers`, `postgresql_huge_pages`, `postgresql_temp_buffers`, `postgresql_work_mem`, `postgresql_maintenance_work_mem`, `postgresql_effective_cache_size`, `postgresql_random_page_cost` |
| Write-ahead log | `postgresql_wal_level`, `postgresql_fsync`, `postgresql_synchronous_commit`, `postgresql_min_wal_size`, `postgresql_max_wal_size`, `postgresql_max_wal_senders` |
| Autovacuum, logging, locale | `postgresql_autovacuum`, `postgresql_log_destination`, `postgresql_log_line_prefix`, `postgresql_log_timezone`, `postgresql_timezone` |
| Libraries | `postgresql_shared_preload_libraries` |

Values are written quoted, which PostgreSQL accepts for every type; `true` and `false` become `on` and `off`, and lists are joined with commas. A setting given both as a variable and in `postgresql_settings` takes the `postgresql_settings` value, the later one in the file.

### Client authentication

Each item of `postgresql_hba` is one of:

- a rule with `type`, `database`, `user`, `address` (left out for `local`), `method` and optional `options`, written in the columns of the package's file;
- a string, written as comment lines: each line after `# `, an empty line as `#`;
- an empty string `''`, written as an empty line.

Nothing else is added between the items. The default writes the rules and comments of the package's `pg_hba.conf`, without its documentation header. The list replaces the whole file, so include the local rules when overriding it.

## Usage

```yaml
postgresql_listen_addresses: '*'
postgresql_shared_buffers: 2GB
postgresql_shared_preload_libraries: [pg_stat_statements]
postgresql_settings:
  pg_stat_statements.track: all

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

The Molecule scenario in `molecule/default` installs and starts the server with the default settings and the service enabled in an unprivileged Debian container, then applies settings that need a restart and new client authentication rules, checks that a second run changes nothing and verifies the package and the settings and rules of the running server:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
