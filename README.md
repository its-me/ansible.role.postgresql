# ansible role postgresql

Installs and configures a PostgreSQL server on Debian from the PostgreSQL repository (apt.postgresql.org).

## What it does

- Adds the PostgreSQL repository and its key and installs `postgresql-<version>` through the `apt` role. The package creates the cluster `<version>/main`.
- Writes two drop-in files to the cluster's `conf.d`, read after `postgresql.conf`, which stays as the package installed it: `50-autotuning.conf` with settings derived from the memory, CPUs and storage given to PostgreSQL, and `60-connections.conf` with the connection settings given a value, only when at least one is given. Settings left empty are left out, keeping the value of `postgresql.conf`.
- Writes `pg_hba.conf` from a list of rules; the default rules are the ones of the package.
- Checks the configuration files as a start would, before the server uses them: an invalid value or an unknown setting fails the run, and the server keeps running with its last good values.
- After a change, reloads the server, unless the run has just started it. Then, on every run, compares the files with the running server: settings that only apply on start, such as `shared_buffers`, lead to a restart when added, changed or removed, also when an earlier run stopped before applying them, and an error in `pg_hba.conf` fails the run.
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
| `postgresql_autotuning_file` | `<config_dir>/conf.d/50-autotuning.conf` | Drop-in file for the settings derived from the resources |
| `postgresql_config_file` | `<config_dir>/conf.d/60-connections.conf` | Drop-in file for the connection settings |
| `postgresql_hba_file` | `<config_dir>/pg_hba.conf` | Client authentication file |
| `postgresql_data_dir` | `/var/lib/postgresql/<version>/<cluster>` | Cluster data directory, used to check the configuration files |
| `postgresql_memory` | `all` | Memory dedicated to PostgreSQL, such as `4GB`, or `all` for the memory of the host |
| `postgresql_cpus` | `all` | CPUs dedicated to PostgreSQL, a number or `all` for the vCPUs of the host |
| `postgresql_storage` | `ssd` | Storage of the data, `ssd` or `hdd` |
| `postgresql_listen_addresses` | | `listen_addresses`, a string or a list joined with commas |
| `postgresql_max_connections` | | `max_connections`, also used to derive `work_mem` |
| `postgresql_hba` | package rules | `pg_hba.conf` rules |

### Settings

`postgresql_listen_addresses` and `postgresql_max_connections` set the settings of the same name in `postgresql_config_file`. Left empty (`null`), the default, they are left out, keeping the values of `postgresql.conf`; with both empty, the role removes the file. Values are written quoted, which PostgreSQL accepts for every type.

### Autotuning

From the resources dedicated to PostgreSQL, the role writes these settings to `postgresql_autotuning_file`, one group per resource. The settings have no variables of their own: they follow the resources given. A resource left empty (`null`) derives nothing, and the values of `postgresql.conf` apply.

The defaults `all` take the whole memory and all the vCPUs of the host (`ansible_facts['memtotal_mb']`, `ansible_facts['processor_vcpus']`), meant for a host that runs only PostgreSQL; elsewhere give its share, such as `4GB` and `2`.

**Memory** (`postgresql_memory`, such as `4GB`, `512MB` or `all`):

| Setting | Derived value | With `4GB` and 4 CPUs |
|---|---|---|
| `shared_buffers` | 1/4 of the memory | `1024MB` |
| `effective_cache_size` | 3/4 of the memory | `3072MB` |
| `maintenance_work_mem` | 1/16 of the memory, at most `2GB` | `256MB` |
| `autovacuum_work_mem` | 1/32 of the memory, at most `1GB`, so the autovacuum workers don't each take `maintenance_work_mem` | `128MB` |
| `work_mem` | the other 3/4 of the memory, shared by 3 operations of each of `max_connections` (`postgresql_max_connections`, or 100 when empty) and by the parallel workers of a query, at least `64kB` | `5242kB` |
| `huge_pages` | `try` from `32GB` up, otherwise left out | |

**CPUs** (`postgresql_cpus`, a number or `all`):

| Setting | Derived value | With 4 CPUs |
|---|---|---|
| `max_worker_processes` | the CPUs, at least 8 | `8` |
| `max_parallel_workers` | the CPUs | `4` |
| `max_parallel_workers_per_gather` | half the CPUs, at most 4 | `2` |
| `max_parallel_maintenance_workers` | half the CPUs, at most 4 | `2` |

**Storage** (`postgresql_storage`, `ssd` or `hdd`):

| Setting | `ssd` | `hdd` |
|---|---|---|
| `random_page_cost` | `1.1` | `4` |
| `effective_io_concurrency` | `200` | `2` |
| `maintenance_io_concurrency` | `200` | `10` |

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
postgresql_cpus: 4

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

The Molecule scenario in `molecule/default` installs and starts the server with the package settings and the service enabled in an unprivileged Debian container, then applies settings that need a restart, derived from the resources given, and client authentication rules, checks that a second run changes nothing and verifies the package, the settings of the running server and the rules. It then checks how changes are applied:

- a setting that applies on start, added beside the role's files as if an earlier run stopped before its restart, leads to a restart on the next run, and so does its removal;
- an invalid setting fails the run before the server uses it, and the server keeps running with its values;
- a server stopped while its files changed reads them on its start, without a reload;
- with no connection settings given, the role removes their file and the server goes back to the package settings.

Run it with the Docker socket mounted:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
