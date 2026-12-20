# How to use a dedicated PostgreSQL test database

The offline demos require no database or permissions. This guide covers the connected desktop preview.

**Choose the database before connecting.** Create a dedicated database named **PGTuningLab** on each isolated test server. In the connection form replace `postgres` with `PGTuningLab` (exact case, without quotes). Check the server, port, database and role after connecting and again on the Load Testing confirmation. A saved profile uses its stored database even if you edit the form.

**The target stays fixed for the connection.** Setup, warm-up, measurement, Stop cleanup and Retry teardown use the original database and login. Selecting a workload, changing rows or viewing another database in inventory never redirects a run. To change targets, finish teardown, disconnect and reconnect. The name is a recommendation. The desktop does not create the database, enforce its name or detect production.

A separate database keeps synthetic objects together. CPU, RAM, storage, WAL, checkpoints and replication still share cluster resources. A server-wide change can affect every database. Use a disposable, writable test instance without production traffic. Start small and check free space for tables, indexes, temporary spills and WAL before increasing the size.

## One-time setup by the DBA

Use a provisioning account with permission to create roles and databases. Keep the DBA as database owner. Run each statement separately with autocommit on, in a maintenance connection. This example assumes a **new** database and role. Do not revoke access on an existing shared database.

```sql
CREATE ROLE pgtl_runner LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE
    NOREPLICATION NOBYPASSRLS;
CREATE DATABASE "PGTuningLab";
REVOKE ALL ON DATABASE "PGTuningLab" FROM PUBLIC;
GRANT CONNECT, CREATE ON DATABASE "PGTuningLab" TO pgtl_runner;
```

Set the password through the DBA's secure credential workflow, for example `\password pgtl_runner` in psql. Allow the workstation to reach the PostgreSQL port and authorize the specific database, login and client address in the server's authentication rules. Prefer verified TLS and SCRAM. Use a direct connection to the same writable server for every session. Allow the main connection, one builder, one connection per client and a read-only statistics connection. At eight clients that is eleven connections. Optional extension sampling can use one more. Leave room for cleanup and administration.

## Check before running

Connect as the runner to **PGTuningLab**. The first two checks should be true, the last two false. Verify the database name and effective role as well.

```sql
SELECT current_database(), current_user,
       has_database_privilege(current_database(), 'CONNECT') AS can_connect,
       has_database_privilege(current_database(), 'CREATE') AS can_create_schema,
       pg_is_in_recovery() AS standby,
       current_setting('transaction_read_only')::boolean AS read_only;
```

These checks do not test disk space, concurrent connection limits or site-specific restrictions. Confirm the displayed target before checking the consent box. Start with 1,000 rows.

| Operation | Required access |
|---|---|
| Connect, discover settings, edit previews and export | A login with database `CONNECT`, normal PostgreSQL catalog visibility, schema usage and built-in function execution. Local file access for import and export. |
| Build and warm up | Database `CREATE` permits a fresh `pgtl_<random ID>` schema. The runner owns it and revokes public access. Owner rights cover creating tables, indexes, constraints and foreign keys, loading rows and running `ANALYZE`. A nondefault tablespace may require separate `CREATE` on that tablespace. |
| Measure Current, Suggested and Proposed | Same login and owner rights on the generated objects, including reads, inserts, updates and row locks. Normal session `SET` access for the nine controls, search path and timeouts, plus readback from `pg_settings`. No permanent server changes are needed. |
| Stop, automatic teardown and Retry teardown | Keep the login, connection access and ownership intact through cleanup. The client cancels its own work. A fresh connection checks that the effective role owns the schema, then drops the known tables and schema in a transaction using `RESTRICT`. There is no separate grantable `DROP` privilege. |

The desktop suite uses ordinary logged tables. On a standard installation it needs no database ownership, `TEMPORARY`, `CREATE` in `public`, rights to application tables, extension installation, `pg_signal_backend`, cluster-wide maintenance role or superuser. Keep standard owner rights intact. Check custom default privileges so other roles do not inherit access to generated objects.

**Rounds and row counts.** In Load Testing choose **Rounds** beside **Operations / client** before starting. **1 · exploratory** shows Round 1 and All rounds, which cover the same sample. **3 · rotate order** repeats each distinct configuration three times at the same size, rotating execution order. The chart then offers All rounds and rounds 1–3. Running 250K, 750K and 1M separately produces three independent runs. Record the results before starting another run for that workload.

## If teardown is interrupted

1. Select **Stop** once. Keep the app open until it confirms removal. A rollback or an outstanding lock can delay cleanup.
2. If cleanup is pending, retain the original login and restore connectivity. Resolve conflicting locks or dependencies with the DBA, then choose **Retry teardown** in the same session. The app checks ownership and refuses to cascade into other objects.
3. After an abrupt exit, the in-memory retry record may be gone. Have the DBA check the original database for candidates using this read-only query.

```sql
SELECT current_database(), nspname, pg_get_userbyid(nspowner) AS owner
FROM pg_catalog.pg_namespace
WHERE nspname ~ '^pgtl_[0-9a-f]{32}$'
ORDER BY nspname;
```

A matching name alone never establishes that a schema is abandoned. Verify the owner, run, contained objects, dependencies and absence of active clients. Have the owner or DBA remove only verified test objects with qualified names and `RESTRICT`, then recheck. Avoid wildcard cleanup and `CASCADE`. Teardown leaves the dedicated database and login available for later tests. It cannot undo WAL or resource usage.

## Server Performance during a test

Standard and scalability tests automatically record cluster statistics. The sampler opens a separate read-only connection to the same endpoint, database and role. It reads `pg_stat_database`, `pg_stat_wal`, `pg_stat_activity` and `pg_locks`. On a standard installation no additional grant is required to run tests. Restricted visibility can hide activity across roles. For a trusted observer, the DBA can consider `pg_read_all_stats`, which exposes much more than these counters. Leave the test login unprivileged if that visibility is unnecessary.

**Include host counters** is optional. For a remote Windows server the signed-in Windows account needs CIM access over DCOM to the PostgreSQL process, operating system, formatted processor and physical disk performance classes. Only enable this for trusted hosts. For remote Linux, the connected database needs the optional `system_stats` extension, schema usage and permission to execute `pg_sys_cpu_usage_info()`, `pg_sys_memory_info()` and `pg_sys_io_analysis_info()` for their respective counters. No server agent or extension is installed by the desktop. Missing OS access or incompatible counters leave gaps.

Use **View recorded server metrics** after the run. The ten latest timelines are held in memory for this connection. Export the timeline CSV before disconnecting. It includes workload details, phase timestamps and machine activity. Keep the export private.

## Optional features and administrator access

Keep elevated access separate from the runner. Use an authorized monitoring or DBA connection only for the operation that needs it. The app does not provision grants. Missing optional permissions can limit reports, disable actions or yield an incomplete backup.

| Feature | Additional access or conditions |
|---|---|
| Full settings, activity, sizes and table statistics | Ordinary reports use accessible catalogs and statistics views. For restricted details consider `pg_read_all_settings` and `pg_read_all_stats` as appropriate. Database sizes require `CONNECT` there or statistics privileges. Tablespace sizes require applicable tablespace access or statistics privileges. Avoid granting write access just to see sizes. |
| Index fragmentation and host information | An administrator installs any optional extensions in the connected database. Grant schema `USAGE` and `EXECUTE` on the needed functions only. Index analysis uses `pgstattuple`'s `pgstatindex(regclass)`. Host information uses `system_stats` functions `pg_sys_os_info()` and `pg_sys_memory_info()`. |
| OS and resource counters | Local process counters require OS permission to inspect PostgreSQL processes. WAL sampling uses `pg_current_wal_insert_lsn()` and `pg_wal_lsn_diff()`. Windows host inspection uses the signed-in Windows account, PowerShell and CIM access to process, OS, processor, disk, partition and volume classes. Remote Windows needs authorized DCOM/WMI connectivity and remote namespace access. Volume analysis also needs permission for `Win32_Volume.DefragAnalysis`. Remote Linux host details can be unavailable. |
| Apply to session and clear override | The nine shared controls use ordinary user-context settings. Allow `SET`, `RESET`, `set_config` and catalog readback. Server Configuration marks other settings as plan only or read only. |
| Save to server | On a writable, supported cluster the app checks cluster identity, file entries and timestamps. It needs access to `pg_control_system()`, `pg_file_settings`, `pg_stat_file(text)` for the files and `pg_conf_load_time()`, plus `ALTER SYSTEM` for the particular parameter and `EXECUTE` on `pg_reload_conf()`. Clear session overrides first. Pending edits, source conflicts, managed service restrictions or failed verification can block saving. Reload can activate unrelated edits. |
| Manual backup and offline extraction | Read visible `pg_settings` values. Use a writable local `Recover` directory beside the executable and protect the user's local key store. Preserve the Windows account, profile and keys needed to decrypt backups. Extraction needs local file access only. Saved logins are also tied to the Windows user. |
| Configuration file capture and online recovery | In addition to identity and file visibility, the DBA needs visibility of `config_file` and `data_directory`, and execution of `pg_read_binary_file(text,bigint,bigint,boolean)` with access to the actual paths. Check the reported file count. A settings-only backup cannot restore missing files. Online recovery requires a matching target and configuration, permission to set or reset **each** affected parameter with `ALTER SYSTEM`, and reload access. Changes are nontransactional. |
| Offline file restoration and restart | An authorized server operator needs OS rights to stop and start PostgreSQL, inspect and restore the correct files, preserve ownership and permissions, and verify startup. Reconnect and confirm effective values. Restart settings require a PostgreSQL service restart. A database login alone cannot perform OS recovery. |

Server-file access can expose credentials and unrelated data. Keep it under DBA control. Never grant the benchmark login broad file roles, superuser or configuration rights for ordinary testing. A configuration backup does not protect database contents.

## PostgreSQL references

[Privileges](https://www.postgresql.org/docs/18/ddl-priv.html) · [Schema ownership and removal](https://www.postgresql.org/docs/18/sql-dropschema.html) · [ANALYZE](https://www.postgresql.org/docs/18/sql-analyze.html) · [Predefined roles](https://www.postgresql.org/docs/18/predefined-roles.html) · [ALTER SYSTEM](https://www.postgresql.org/docs/18/sql-altersystem.html) · [Configuration file visibility](https://www.postgresql.org/docs/18/view-pg-file-settings.html) · [Administrative functions](https://www.postgresql.org/docs/18/functions-admin.html)
