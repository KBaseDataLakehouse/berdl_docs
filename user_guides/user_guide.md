# User Guide: Accessing BERDL JupyterHub

## Prerequisites

Before you begin, ensure you have:
* **KBase Account** - Register at https://narrative.kbase.us/ if you don't have one
* **ORCID Account linked with MFA enabled** - Required for authentication
* **BERDL_USER group membership** - Contact KBase System Admin team for access

## Step-by-Step Guide

### 1. Access BERDL JupyterHub

Navigate to BERDL JupyterHub:

```
https://hub.berdl.kbase.us/
```

> **💡 Accessing Other Environments:**
>
> Development (`https://hub.dev.berdl.kbase.us/`) and staging (`https://hub.stage.berdl.kbase.us/`) are reachable only through the KBase SSH tunnel:
> 1. Open the tunnel (a SOCKS5 proxy on port 1338) as in [Accessing storage from your laptop](s3_guide.md#accessing-storage-from-your-laptop), step 2.
> 2. Point your browser at it. In Firefox, use **Settings → Network Settings → Manual proxy configuration**: SOCKS host `127.0.0.1`, port `1338`, **SOCKS v5**, and tick **Proxy DNS when using SOCKS v5**. Or use a proxy-switcher extension (for example Proxy SwitchyOmega) with a rule that sends only `*.berdl.kbase.us` through the proxy.
>
> Switch back to a direct connection when you're done.

This will open the JupyterHub login interface.

<img src="screen_shots/login.png" alt="login" style="max-width: 800px;">

### 2. Log In with Your KBase Credentials

Log in to KBase **with ORCID** and complete ORCID's two-factor prompt. BERDL checks that two-factor authentication was used for this login, so signing in with Google or Globus is refused (you see a "two-factor authentication required" page) even if your account has ORCID linked.

> **⚠️ Important Authentication Requirements:**
> - If you don't have a KBase account yet, you'll need to register at https://narrative.kbase.us/ before proceeding.
> - **Your KBase account must be linked to ORCID**
>   - To link your ORCID account: At https://narrative.kbase.us/ → Click on your username (top right) → My Account → Linked Providers → Link with ORCID
>
>      <img src="screen_shots/link_ORCID.png" alt="link_ORCID" style="max-width: 600px;">
>
> - **Two-factor authentication (2FA) must be enabled on your ORCID account and used when you log in**
>   - To enable 2FA: Go to https://orcid.org/account → Click on your username → Account settings → Two-factor authentication (see [ORCID's 2FA instructions](https://support.orcid.org/hc/en-us/articles/360006971673-Secure-your-account-with-two-factor-authentication))
>
>      <img src="screen_shots/ORCID_MFA.png" alt="ORCID_MFA" style="max-width: 600px;">
>
> - **Your account must be added to the BERDL_USER group**
>   - If you see an error message like the one below, please [contact the KBase Platform team](https://docs.kbase.us/troubleshooting/support) to have your KBase account added to the appropriate user group.
>
>      <img src="screen_shots/require_role.png" alt="require_role" style="max-width: 400px;">

### 3. Data Access
By default, you have **read/write access** to:
- Your personal Iceberg catalog (`my`) — create namespaces and tables here
- Your personal file storage (`s3a://cdm-lake/users-general-warehouse/{username}/`) — free-form files such as CSVs, TSVs, raw exports, and staged inputs

You can also use the tenant catalogs you belong to (e.g., `kbase`) for shared team data. Tenant membership is read-only or read-write; see [Permission Levels Explained](requesting-tenant-access.md#permission-levels-explained).

Your tables live under `s3a://cdm-lake/users-sql-warehouse/{username}/`. That prefix is managed by the catalog: you can list it, but you cannot write files into it directly. Write tables through Spark (see the [Tenant SQL Warehouse Guide](tenant_sql_warehouse_guide.md)) and put everything else in your file storage. The [Object Storage (S3) Guide](s3_guide.md#what-you-can-access-and-why-you-get-accessdenied) explains which prefixes you can write to.

For questions about data access or permissions, please reach out to the BERDL Platform team.

### 4. Access the Workspace

#### 4.1 Home Directory
After logging in, click on `username` (your KBase username) under the `FAVORITES` section to access your personal home directory.
This directory is exclusive to your account and is where you can store your notebooks and files.

#### 4.2 Shared Directory
To access shared resources and example notebooks, click on the `Global Share` folder icon. This directory contains shared content available to all users.

#### 4.3 Uploading Many Files
Before you upload many files at once through the file browser, open a folder that is not inside a git repository (a folder you cloned, or one under it). Inside a repository, the Git extension checks the repository's status once for every file you upload. Those checks pile up, so while the upload runs the Git tab answers late or not at all and your server stays busy, even with the Git tab closed.

If the files must end up inside a repository, upload them as one `.zip` file and unpack it in a terminal (`unzip files.zip -d <folder>`); files a terminal writes do not start these checks. Large data is usually better kept outside the repository anyway.

### 5. Using Pre-loaded Functions

BERDL JupyterHub automatically loads helper functions and utilities when you start a notebook. These are imported from the `berdl_notebook_utils` package and are immediately available without any imports needed!

#### 5.1 Creating a Spark Session

Use the `get_spark_session()` function to create or get a Spark session with all necessary configurations:

```python
spark = get_spark_session()
```

This automatically configures:
- Spark Connect server connection
- Apache Iceberg catalogs (personal `my` + tenant catalogs via Polaris) — `spark.sql("SHOW CATALOGS")` or `list_catalogs()` lists them
- S3 object storage access

**Where your Spark runs.** Your session runs on a shared compute pool. Executors are taken from the pool when you run something and released after about a minute of idleness (an executor holding cached or shuffle data stays up to 15 minutes), so the first query after a pause takes a few seconds longer while an executor starts; nothing is reserved while you are idle. Your profile sets the executor size and the most executors you can hold at once (Medium: up to 3 executors of 3 cores / 18 GiB; Large: up to 10 of 6 cores / 36 GiB). Classic (non-Connect) Spark sessions and the create-my-cluster helpers are not available on the pool; `get_spark_session()` is the way in. If a query seems to wait for executors for more than a few seconds, note the time and let the BERDL team know.

Unqualified names resolve in your personal catalog, so `spark.sql("SELECT * FROM analysis.my_table")` reads `my.analysis.my_table`; tenant tables are written as `<tenant>.<namespace>.<table>`. The [Tenant SQL Warehouse Guide](tenant_sql_warehouse_guide.md) covers creating tables and Iceberg features such as time travel and schema evolution.

> **Note:** Delta Lake and the Hive Metastore have been retired. If a notebook still uses `u_<username>__<db>` or `<tenant>_<db>` names, see [Delta Lake Retirement](iceberg_migration_guide.md) for their new names.

#### 5.2 Picking Up New Catalog Access

When you gain access to a tenant while a notebook is already running (for example, a tenant request was approved), call `get_spark_session()` again. It adds the new tenant's catalog to your Spark session without restarting anything, so queries that are running carry on:

```python
spark = get_spark_session()
spark.sql("SHOW CATALOGS").show()  # the new tenant is listed
```

Other notebooks you have open pick the tenant up the same way. Creating a new namespace in the tenant you just joined still needs a Spark Connect restart; that, and what else to expect after a tenant request is approved, is in [Requesting Tenant Access](requesting-tenant-access.md#after-your-request-is-approved).

#### 5.3 Displaying DataFrames

Use the standard `show()` method to display Spark DataFrames:

```python
# Display DataFrame using show()
df = spark.sql("SELECT * FROM my_namespace.my_table")
df.show()
```

**For formatted, interactive display with CSV-like formatting:**

If you would like to display your DataFrame in a formatted table with sorting, filtering, and pagination capabilities, use `display_df()`:

```python
# Display DataFrame in interactive table format
display_df(df)
```

<img src="screen_shots/display_func.png" alt="display_df" style="max-width: 800px;">

> **⚠️ Note:** For a Spark DataFrame, `display_df()` shows at most the first 1,000 rows (it converts them to pandas), but it first counts every row, which runs a full Spark job on a large table. Use `limit()` first to keep it fast. A pandas DataFrame is shown in full, so keep it to a size that fits in memory.
> ```python
> # Fast on large tables - limit rows first
> display_df(df.limit(100))
> ```

### 6. Accessing Data

BERDL provides prebuilt functions to explore and query your data. All functions are automatically loaded - no imports needed!

#### 6.1 Listing Databases (Namespaces)

Use `get_databases()` to list all namespaces you have access to. Each is returned in `catalog.namespace` form (e.g. `my.analysis`, `kbase.genomes`) and can be used directly in a query. Your personal namespaces appear twice, as `my.<namespace>` and `<username>.<namespace>`: they are the same namespace, and Trino accepts only the username form.

```python
# Get list of all databases/namespaces as a Python list (the default is a JSON string)
databases = get_databases(return_json=False)
print(f"Available databases: {databases}")
```

#### 6.2 Listing Tables in a Database

Use `get_tables()` to list all tables in a specific namespace:

```python
# List all tables in a namespace
tables = get_tables("my.my_namespace", return_json=False)
print(f"Tables in my.my_namespace: {tables}")
```

#### 6.3 Getting Table Schema

Use `get_table_schema()` to view the structure of a table:

```python
# Get the column names of a table (detailed=True adds types and other column details)
schema = get_table_schema("my.my_namespace", "my_table", return_json=False)
print(schema)
```

#### 6.4 Getting Complete Database Structure

Use `get_db_structure()` to see every namespace you can access with its tables and their columns. It reads every namespace in every catalog you can see, so with many tenants it can take a minute or more; for one namespace, use `get_tables()` and `get_table_schema()` instead:

```python
# Get the complete structure: {namespace: {table: [columns]}}
db_structure = get_db_structure(with_schema=True, return_json=False)
for namespace, tables in db_structure.items():
    for table, columns in tables.items():
        print(f"{namespace}.{table}: {columns}")
```

To explore and query your tables in natural language from a terminal, see [Claude Code with the BERDL Data Lake](claude_code_guide.md).

## Installing your own Python packages

In a terminal, `pip install` only works inside an activated **virtual environment**.
Outside one it stops with `ERROR: Could not find an activated virtualenv (required)`. The
image's own Python environment is read-only as well, so `pip`, `uv` and `conda install`
cannot change it. Create a venv once and install into it:

```bash
python -m venv --system-site-packages ~/envs/myproj && source ~/envs/myproj/bin/activate
pip install <package>
python -m ipykernel install --user --name myproj --display-name "Python (myproj)"   # optional: use it as a kernel
```

`--system-site-packages` keeps the image's packages (PySpark, pandas,
`berdl_notebook_utils`, and the `ipykernel` the kernel line uses) available inside the
venv; leave it out for an environment without the image's packages (only PySpark stays
importable; pandas, `berdl_notebook_utils` and the pre-loaded helpers do not, and you need
`pip install ipykernel` to use it as a kernel). The
[custom packages guide](custom_packages_guide.md) walks through this step by step.

For **tools from conda** (for example bioconda programs such as BLAST or HMMER), create a
conda environment in your home; it persists across server restarts:

```bash
conda create -p ~/envs/bio -c conda-forge -c bioconda <tool>
eval "$(conda shell.bash hook)" && conda activate ~/envs/bio   # or run one command: conda run -p ~/envs/bio <tool>
```

Inside an activated conda environment, `pip` stops with the same virtualenv message,
because a conda environment is not a virtualenv. Install with `conda install`, or, for a
package only on PyPI, run `PIP_REQUIRE_VIRTUALENV=0 pip install <package>` while that
environment is active (it installs into that environment).

For a **command-line tool**, use `pipx`, which gives each tool its own environment:

```bash
pipx install --system-site-packages <package or git+https://… URL>
printf '\nexport PATH="$PATH:$HOME/.local/bin"\n' >> ~/.custom_profile   # once; then open a new terminal
```

pipx puts the tool's command in `~/.local/bin`, which is not on your `PATH` until you add
it. Add it in `~/.custom_profile`, not with `pipx ensurepath`: that edits `~/.bashrc` and
`~/.bash_profile`, which BERDL replaces every time your server starts. For KIND, KOROS or
an app build you want to test in KIND, follow the
[KIND guide](kind_guide.md#running-your-own-build-of-kind-koros-or-an-app) instead.

In a notebook, the same rule applies: `%pip install <package>` works in one of your venv
kernels (it installs into that venv) and stops with the same message in the default
**Python 3 (ipykernel)** kernel. Create a venv kernel as shown above and switch the notebook
to it. In a notebook use `%pip`, not `!pip`: `!pip` runs the image's pip even in a venv
kernel.

No new package goes into `~/.local`, where it would shadow the image's copy — and, for a
package that ships a JupyterLab extension, override the image's extension in your browser.
The notebook server, terminals and KIND ignore `~/.local` packages on purpose
(`PYTHONNOUSERSITE=1`): a stray `pip install --user` package there once stopped servers from
starting. Don't work around it with `PYTHONPATH=~/.local/...`.

## Troubleshooting

### Restarting Your Server

If you encounter issues with your notebook environment (such as kernel errors, connection problems, or need to apply environment updates), you can restart your JupyterHub server:

**Step 1:** In JupyterLab, click **File** → **Hub Control Panel**

**Step 2:** Click the **Stop My Server** button

**Step 3:** Wait for the "Stop My Server" button to disappear (this may take 10-30 seconds)

**Step 4:** Once the button disappears, click **Start My Server** to start a fresh server instance

> **⚠️ Note:** Stopping your server will close all running notebooks and kernels. Make sure to save your work before restarting.

> **💡 Tip:** Your files in your home directory are persistent and will not be deleted when you restart your server.

### Fixing Spark Problems

Work through these steps in order and stop at the first one that fixes the problem:

1. [Restart your Spark Connect server](#restarting-your-spark-connect-server-preferred-first-step) — fixes most Spark issues
2. [Refresh your Spark environment](#refreshing-your-spark-environment) — if the restart didn't help
3. [Rotate your credentials](#rotating-your-credentials) — last resort only

### Restarting Your Spark Connect Server (Preferred First Step)

**Preferred fix for most Spark issues.** It restarts only your Spark Connect server, which picks up your current catalog list as it starts.

Common symptoms it fixes:

- `spark.sql("SHOW CATALOGS")` returns only `spark_catalog` — your Iceberg catalogs are missing
- Queries fail with `SCHEMA_NOT_FOUND` for schemas you know exist
- `get_spark_session()` fails with `Spark Connect server is not listening on … and could not be started`, `Spark Connect session did not respond within 90s`, or `RETRIES_EXCEEDED`
- Your Spark session is unresponsive

**The fix:** in any notebook cell, run

```python
start_spark_connect_server(force_restart=True)
```

then get a fresh session:

```python
spark = get_spark_session()
```

The restart ends every Spark session on your server; other notebooks you have open also need `spark = get_spark_session()` before their next Spark query.

> **💡 Tip:** If your Iceberg catalogs are still missing afterwards, restart your kernel (**Kernel → Restart Kernel**) and run the same commands again — a kernel restart re-runs the catalog discovery your Spark configuration depends on.

If the problem persists, refresh your Spark environment (below).

### Refreshing Your Spark Environment

If restarting Spark Connect didn't help, run

```python
refresh_spark_environment()
spark = get_spark_session()
```

This does everything the restart does and also refreshes your Trino catalog. It returns the status of each step, so you can see which one failed:

```python
{
  'credentials':      {'status': 'ok', 'username': '<your-username>', 'rotated': False},
  'polaris_catalog':  {'status': 'ok', 'personal_catalog': 'user_<your-username>', 'tenant_catalogs': [...]},
  'spark_session_stopped': True,
  'spark_connect':    {'pid': '...', ...},
  'trino_catalogs':   {'status': 'ok'},
}
```

If the problem persists (especially `403 AccessDenied` errors), rotate your credentials (below) as a last resort.

### Rotating Your Credentials

> **⚠️ Last resort: rotating revokes your old credentials.** `refresh_spark_environment(rotate=True)` issues you **new S3 and Polaris (Iceberg) secrets** and revokes the old ones immediately. Anything else still using the old ones (Spark sessions in other notebooks, `boto3`/`fsspec` clients created before the rotation, open Trino connections, running scripts, remote connections) fails until it reconnects. [Restart Spark Connect](#restarting-your-spark-connect-server-preferred-first-step) and [refresh your environment](#refreshing-your-spark-environment) first, and don't rotate just to pick up new tenant or catalog access. Never rotate in a loop, a retry handler or several processes at once.

Rotate when your **storage credentials have drifted out of sync** with the platform and neither a restart nor a refresh fixes it — even though you're logged in, every data-touching operation silently fails. Common symptoms:

- The **Tenant Browser** spins forever and never renders any folders
- **Folder favorites** under `FAVORITES` show up empty
- The notebook UI feels unusually slow (typing in a cell lags, cells take a long time to start)
- `get_spark_session()` hangs or fails to start the Spark Connect server
- Spark Connect server logs (in `~/.spark/connect-server-logs/`) show:
  ```
  java.nio.file.AccessDeniedException: s3a://cdm-spark-job-logs/spark-job-logs/<username>:
    getFileStatus ... Status Code: 403
  ```
- Reads or writes to your personal/tenant warehouses return `403 AccessDenied` even though you have permission

**The fix:** in any notebook cell, run

```python
refresh_spark_environment(rotate=True)
```

This single call:
1. **Rotates your S3 credentials with the platform** (new secret; the old one stops working)
2. **Rotates your Polaris (Iceberg) credentials** (same)
3. Re-fetches your Polaris catalog list
4. Stops the existing Spark session
5. Restarts the Spark Connect server with the new credentials
6. Refreshes your Trino dynamic catalogs

You should see output similar to:

```python
{
  'credentials':      {'status': 'ok', 'username': '<your-username>', 'rotated': True},
  'polaris_catalog':  {'status': 'ok', 'personal_catalog': 'user_<your-username>', 'tenant_catalogs': [...]},
  'spark_session_stopped': True,
  'spark_connect':    {'pid': '...', ...},
  'trino_catalogs':   {'status': 'ok'},
}
```

**Step 1:** Run `refresh_spark_environment(rotate=True)` in any cell. Wait for it to complete (~15-30 seconds).

**Step 2:** Refresh your browser tab. The Tenant Browser and favorites should now render normally.

**Step 3:** (Only if step 2 doesn't resolve it) Restart your server using the steps in [Restarting Your Server](#restarting-your-server) above.

> **⚠️ Note:** If you still see errors after rotating plus a server restart plus a browser refresh, please reach out to the BERDL Platform team with a screenshot of the function's output and any visible error message — there are a handful of rarer failure modes that need platform-side intervention.
