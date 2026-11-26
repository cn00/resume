```sql
INSTALL cache_httpfs FROM community;
LOAD cache_httpfs;

CREATE SECRET if not exists duckdb_objfs_s3 (
  TYPE S3,
  PROVIDER credential_chain,
  PROFILE use1,
  REGION 'us-east-1',
  SCOPE 's3://databricks-cn/duckdb-data'
);
```

```sql

INSTALL duckdb_object_storage FROM community;
LOAD duckdb_object_storage;
SET duckdb_objfs_backend = 's3';
SET duckdb_objfs_bucket = 'databricks-cn';
SET duckdb_objfs_root = 'duckdb-data';
ATTACH 'duckdb_objfs://analytics.db' AS analytics;
```

```sql
show schemas;
```

```sql
use analytics.main;
create table if not exists analytics.main.extensions as
from duckdb_extensions();
```

```sql
-- update analytics.main.my_table
-- set loaded = true;
from analytics.main.my_table;
```

```sql
create table if not exists analytics.main.settings as
from duckdb_settings();
```

```sql
CALL odata_expose_schema('analytics.main');
```

```sql
-- call odata_stop();
call odata_serve(token:='E5B6C1BD7F9090412F689802718F7E00', read_only := false);
```

```sql
call odata_status();
```

```sql
-- install odata from community;
load odata ;
```