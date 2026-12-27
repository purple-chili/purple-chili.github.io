# I/O Operations

## Data Type Mapping

The I/O functions support automatic data type conversion using the following mapping:

| Type        | Polars DataType        |
| ----------- | ---------------------- |
| `bool`      | Boolean                |
| `u8`        | UInt8                  |
| `u16`       | UInt16                 |
| `u32`       | UInt32                 |
| `u64`       | UInt64                 |
| `i8`        | Int8                   |
| `i16`       | Int16                  |
| `i32`       | Int32                  |
| `i64`       | Int64                  |
| `i128`      | Int128                 |
| `f32`       | Float32                |
| `f64`       | Float64                |
| `date`      | Date                   |
| `timestamp` | Datetime(Nanoseconds)  |
| `datetime`  | Datetime(Milliseconds) |
| `time`      | Time                   |
| `duration`  | Duration(Nanoseconds)  |
| `sym`       | Categorical            |
| `cat`       | Categorical            |
| `str`       | String                 |

## File Reading Functions

### `rcsv`

Reads a CSV file and returns a DataFrame.

| Parameters    | Type       | Description                                          |
| ------------- | ---------- | ---------------------------------------------------- |
| path          | str or sym | File path to the CSV file                            |
| has_header    | bool       | Whether the CSV has a header row                     |
| separator     | str        | Single character separator (e.g., "," for comma)     |
| ignore_errors | bool       | Whether to ignore parsing errors                     |
| dtypes        | dict       | schema dictionary mapping column names to data types |

**Example:**

=== "chili"

    ```chili
    // Read CSV with custom schema
    dtypes: {col1:`i64, col2:`str, col3:`f64};
    df = rcsv("data.csv", 1b, ",", 1b, dtypes);
    // or read all columns
    df = rcsv("data.csv", 1b, ",", 1b, {});
    ```

=== "pepper"

    ```pepper
    // Read CSV with custom schema
    dtypes: {col1:`i64; col2:`str; col3:`f64};
    df = rcsv["data.csv"; 1b; ","; 1b; dtypes];
    // or read all columns
    df = rcsv["data.csv"; 1b; ","; 1b; {}];
    ```

### `rjson`

Reads a JSON file and returns a DataFrame.

| Parameters | Type       | Description                                          |
| ---------- | ---------- | ---------------------------------------------------- |
| path       | str or sym | File path to the JSON file                           |
| dtypes     | dict       | schema dictionary mapping column names to data types |

**Example:**

=== "chili"

    ```chili
    // Read JSON with custom schema
    dtypes: {id:`i64, name:`str, value:`f64};
    df = rjson("data.json", dtypes);
    // Read JSON with no schema
    df = rjson("data.json", {});
    ```

=== "pepper"

    ```pepper
    // Read JSON with custom schema
    dtypes: {id:`i64; name:`str; value:`f64};
    df = rjson["data.json"; dtypes];
    // Read JSON with no schema
    df = rjson["data.json"; {}];
    ```

### `rparquet`

Reads a Parquet file and returns a DataFrame.

When given an explicit local file path, `rparquet` reads the metadata and rows
from the same file mapping. If a writer publishes a complete replacement with
an atomic rename while the read is in progress, the read finishes against the
version it opened.

| Parameters | Type       | Description                                    |
| ---------- | ---------- | ---------------------------------------------- |
| path       | str or sym | File path to the Parquet file                  |
| n_rows     | i64        | Number of rows to read (0 for all rows)        |
| rechunk    | bool       | Whether to rechunk the data                    |
| columns    | syms       | Column names to select (empty for all columns) |

**Example:**

=== "chili"

    ```chili
    // Read specific columns from Parquet file
    df = rparquet("data.parquet", 1000, 1b, `col1`col2`col3);
    ```

=== "pepper"

    ```pepper
    // Read specific columns from Parquet file
    df = rparquet["data.parquet"; 1000; 1b; `col1`col2`col3];
    ```

### `rtxt`

Reads a text file and returns its contents as a string.

| Parameters | Type       | Description                |
| ---------- | ---------- | -------------------------- |
| path       | str or sym | File path to the text file |

### `rbin`(Pending)

Reads a binary file and returns its contents as a list.

| Parameters | Type       | Description                  |
| ---------- | ---------- | ---------------------------- |
| path       | str or sym | File path to the binary file |

### `rdatabase`(Pending)

Reads a database and returns a DataFrame.

| Parameters   | Type       | Description          |
| ------------ | ---------- | -------------------- |
| database_url | str or sym | Database URL         |
| sql          | str        | SQL query to execute |

### `rexcel`(Pending)

Reads an Excel file and returns a DataFrame.

| Parameters | Type       | Description                 |
| ---------- | ---------- | --------------------------- |
| path       | str or sym | File path to the Excel file |
| sheet_name | str        | Sheet name to read          |

## File Writing Functions

### `wcsv`

Writes a DataFrame to a CSV file.

| Parameters | Type       | Description                                              |
| ---------- | ---------- | -------------------------------------------------------- |
| path       | str or sym | File path to the CSV file                                |
| df         | dataframe  | DataFrame to write                                       |
| separator  | str        | Single character separator (e.g., "," for comma)         |

**Example:**

=== "chili"

    ```chili
    wcsv("output.csv", df, ",");
    ```

=== "pepper"

    ```pepper
    wcsv["output.csv"; df; ","]
    ```

### `wjson`

Writes a DataFrame to a JSON file in JSON Lines format.

| Parameters | Type       | Description                |
| ---------- | ---------- | -------------------------- |
| path       | str or sym | File path to the JSON file |
| df         | dataframe  | DataFrame to write         |

**Example:**

=== "chili"

    ```chili
    wjson("output.json", df);
    ```

=== "pepper"

    ```pepper
      wjson["output.json"; df]
    ```

### `wparquet`

Writes a DataFrame to a local Parquet file using zstd compression and returns
the file size in bytes. The requested level must be between 1 and 22; invalid
levels are rejected before opening or truncating the output file.

| Parameters        | Type       | Description                   |
| ----------------- | ---------- | ----------------------------- |
| path              | str or sym | File path to the Parquet file |
| df                | dataframe  | DataFrame to write            |
| compression_level | int        | Compression level (1-22)      |

Since 0.11.3, this uses the ordered streaming Parquet sink in Rust Polars 0.55.2,
the same writer path used by Python Polars. Defaults use an approximate
122,880-row streaming target, 1 MiB pages, min/max/null-count statistics, and
automatic encoding selection. Distinct-count statistics are disabled.
`POLARS_IDEAL_SINK_MORSEL_SIZE_ROWS` and `POLARS_IDEAL_SINK_MORSEL_SIZE_BYTES`
override the streaming targets; they do not select exact row-group sizing.

Input chunk layout affects row-group boundaries, file size, and file bytes, even
for the same ordered rows and compression level. Automatic compaction changes the
live table's chunk layout over time, so separate snapshots of the same logical
rows can produce different Parquet bytes. Later compaction does not alter an
existing snapshot.

`wparquet` does not currently expose an exact row-group size. Matching zstd
levels or streaming targets does not guarantee byte parity with Python Polars.
Compare schema and ordered values for dataframe equality; exact-byte
reproducibility also requires controlling physical layout, writer options, and
library versions. File hashes alone are not a test of logical dataframe equality.

**Example:**

=== "chili"

    ```chili
    size: wparquet("output.parquet", df, 6);
    ```

=== "pepper"

    ```pepper
    size: wparquet["output.parquet"; df; 6]
    ```

### `wtxt`

Writes text content to a file.

| Parameters | Type       | Description                                                    |
| ---------- | ---------- | -------------------------------------------------------------- |
| path       | str or sym | File path to the text file                                     |
| content    | str        | Text content to write                                          |
| append     | bool       | Whether to append to existing file (true) or overwrite (false) |

**Example:**

=== "chili"

    ```chili
    wtxt("log.txt", "New entry", 1b);
    ```

=== "pepper"

    ```pepper
    wtxt["log.txt"; "New entry"; 1b]
    ```

### `wbin`(Pending)

Writes a string to a binary file.

| Parameters | Type       | Description                  |
| ---------- | ---------- | ---------------------------- |
| path       | str or sym | File path to the binary file |
| data       | any        | Data to write                |

## Database Functions

### `wdatabase`(Pending)

Writes a DataFrame to a database.

| Parameters   | Type       | Description        |
| ------------ | ---------- | ------------------ |
| database_url | str or sym | Database URL       |
| table_name   | sym        | Table name         |
| df           | dataframe  | DataFrame to write |

### `wexcel`(Pending)

Writes a DataFrame to an Excel file.

| Parameters | Type       | Description                 |
| ---------- | ---------- | --------------------------- |
| path       | str or sym | File path to the Excel file |
| sheet_name | str        | Sheet name to write         |
| df         | dataframe  | DataFrame to write          |

## Partitioned Data Functions

### `wpar`

Writes a DataFrame to a date or year partition. Returns the encoded size of the incoming shard in bytes, even when consolidation produces a larger merged file.

| Parameters   | Type        | Description                                                              |
| ------------ | ----------- | ------------------------------------------------------------------------ |
| hdb_path     | str or sym  | Base path for the HDB                                                    |
| partition    | date or i64 | Partition identifier (date or year 1000-3999)                            |
| table        | sym         | Table name                                                               |
| df           | dataframe   | DataFrame to write                                                       |
| sort_columns | syms        | Columns to sort by, but there is no attribute concept for parquet files. |
| rechunk      | bool        | Whether to rechunk and consolidate partitions                            |
| overwrite    | bool        | Whether to overwrite the existing file                                   |

!!! tip

    - Automatically creates table directories if they don't exist, but it won't create the hdb path.
    - Relative database roots are resolved at write time. Brackets in a path or table name are literal.
    - Chili adds a missing partition column. A supplied `date` must be a Polars `Date` and a supplied `year` must be `Int64`. Every value must equal the partition key. Nulls and mismatches fail before publication.
    - Writers stage complete files under `.chili-partition-*` and coordinate publication per table. Appends publish to unused shard numbers. Consolidation merges the staged input with mapped shards before publication. A failed merge leaves the previous partition in place.
    - Overwrite replaces the partition, including any earlier appends. Coordinate overwrites with producers. Readers can open different shards at different publication times during replacement and cleanup.

**Example:**

=== "chili"

    ```chili
    // Write to year-based partition
    size = wpar("/data/hdb", 2024, `prices, df, `symbol, 0b, 0b)

    // Write to date-based partition
    size = wpar("/data/hdb", 2024.01.15, `trades, df, `time, 0b, 0b)
    ```

=== "pepper"

    ```pepper
    // Write to year-based partition
    size = wpar["/data/hdb"; 2024; `prices; df; `symbol; 0b; 0b]

    // Write to date-based partition
    size = wpar["/data/hdb"; 2024.01.15; `trades; df; `time; 0b; 0b]
    ```

### `wparc`

Same as `wpar`, plus a per-call Parquet compression codec. Default compression is `zstd` when omitted / null.

| Parameters   | Type        | Description                                                              |
| ------------ | ----------- | ------------------------------------------------------------------------ |
| hdb_path     | str or sym  | Base path for the HDB                                                    |
| partition    | date or i64 | Partition identifier (date or year 1000-3999)                            |
| table        | sym         | Table name                                                               |
| df           | dataframe   | DataFrame to write                                                       |
| sort_columns | syms        | Columns to sort by                                                       |
| rechunk      | bool        | Whether to rechunk and consolidate partitions                            |
| overwrite    | bool        | Whether to overwrite the existing file                                   |
| compression  | str or null | Codec: `zstd`, `snappy`, `gzip`, `lz4`, `uncompressed` / `none`          |

**Example:**

=== "chili"

    ```chili
    size = wparc("/data/hdb", 2024.01.15, `trades, df, `time, 0b, 1b, "snappy")
    ```

=== "pepper"

    ```pepper
    size = wparc["/data/hdb"; 2024.01.15; `trades; df; `time; 0b; 1b; "snappy"]
    ```

### `wparcBatches`

Writes already ordered DataFrame batches to one date or year partition shard. It preserves the order of the batches and their rows. Each full Parquet row group contains exactly `row_group_rows` rows, independent of input chunk boundaries and thread count. The final group can be shorter.

| Parameter | Type | Description |
| --- | --- | --- |
| hdb_path | str or sym | Existing HDB directory |
| partition | date or i64 | Date or year from 1000 to 3999 |
| table | sym | Table name |
| batches | list | One or more DataFrames with the same schema, in output order |
| row_group_rows | i64 | Positive number of rows per full Parquet row group |
| overwrite | bool | Replace the partition or append a new shard |
| compression | str or null | Same codecs as `wparc`. Null uses Zstd. |

Each batch follows the partition column rules for `wpar`. A mismatch in a later batch cancels the entire staged write. A zero-row batch can supply the schema for an empty write. The return value is the published shard's size in bytes. With overwrite, the replacement is synced and published before old shards are removed.

```chili
bytes = wparcBatches("/data/hdb", 2026.01.01, `trades, batches, 65536, 1b, "snappy")
```

Python's `ChiliEngine.write_partitioned_df_batches` also accepts a generator of Polars DataFrames, so producers can supply each batch on demand.

```python
size = engine.write_partitioned_df_batches(
    batches, "/data/hdb", "trades", "2026.01.01", 65_536,
    overwrite=True, compression="snappy",
)
```

### `load`

Load partitioned tables from a directory on disk.

Recursively traverses the directory tree starting at `path`. For each subdirectory encountered:

- If it contains **partition files** (a date or year followed by an underscore and a suffix, such as `2024.01.01_data` or `2025_01`), it is registered as a partitioned table.
- If it contains **only subdirectories** (no partition files), it is treated as a **namespace** and traversed further.
- **Single files** are registered as non-partitioned tables.

Intermediate directory names are joined with `.` to form qualified table names. Staging files and the schema sentinel do not determine the partition type. Date partitions can predate 1970.

Queries against mounted Parquet tables use one file mapping per selected shard for both planning and reading. An atomic replacement leaves an existing scan on the shard version it opened. A new query can see the replacement. Publish replacements by renaming a complete file. A query can open different shards at different publication times. In Python, a returned LazyFrame retains the native plan and its mapped shards until the plan is released. Each collection runs that plan before applying further Python operations.

If a date or year was mounted and its scan finds no shards, equality, list, and range queries raise an error. Dates and years outside the mounted partitions still use the table's empty schema when there are no matches. In Python, `eval` and `fn_call` surface unwinding Rust evaluation panics as `ChiliEvalError`, which is a subclass of `ChiliError`.

| Parameters | Type       | Description                                |
| ---------- | ---------- | ------------------------------------------ |
| path       | str or sym | Root directory of the partitioned database |

#### Examples

**Flat structure** (single level):

```
/hdb/trade/2024.01.01_abc   → table "trade"
/hdb/order/2025_01          → table "order"
/hdb/ref_data               → table "ref_data" (single file)
```

```
load("/hdb")
```

**Nested structure** (namespace subdirectories):

```
/data/equities/trade/2024.01.01_abc  → table "equities.trade"
/data/equities/order/2025_01         → table "equities.order"
/data/fx/spot/2024.01.01_abc         → table "fx.spot"
```

```
load("/data")
```

## Utility Functions

### `hdel`

Deletes a file.

| Parameters | Type       | Description                |
| ---------- | ---------- | -------------------------- |
| path       | str or sym | File path to the text file |

### `exists`

Checks if a file or directory exists.

| Parameters | Type       | Description                |
| ---------- | ---------- | -------------------------- |
| path       | str or sym | File path to the text file |
