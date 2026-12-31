# parquet_opendal

[![CI](https://github.com/opendal-contrib/parquet_opendal/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/parquet_opendal/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/parquet_opendal.svg)](https://crates.io/crates/parquet_opendal)
[![Crate Downloads](https://img.shields.io/crates/d/parquet_opendal.svg)](https://crates.io/crates/parquet_opendal)
[![docs.rs](https://img.shields.io/docsrs/parquet_opendal)](https://docs.rs/parquet_opendal/0.11.0)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/opendal-contrib/parquet_opendal/blob/main/LICENSE)

`parquet_opendal` provides [`parquet`](https://crates.io/crates/parquet) async IO utilities for [Apache OpenDAL™](https://opendal.apache.org/).

> **Note:** `parquet_opendal` is derived from the Apache OpenDAL parquet integration. It is independently developed and released, and community-maintained outside the Apache Software Foundation (ASF) release process. The Apache OpenDAL PMC does not maintain, audit, endorse, provide user support, or handle security/CVE reports for this project.
>
> Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

## Useful Links

- Repository: [github.com/opendal-contrib/parquet_opendal](https://github.com/opendal-contrib/parquet_opendal)
- Crate: [crates.io/crates/parquet_opendal](https://crates.io/crates/parquet_opendal)
- Documentation: [docs.rs/parquet_opendal/0.11.0](https://docs.rs/parquet_opendal/0.11.0)
- Upgrade notes: [upgrade.md](upgrade.md)

## Compatibility

| `parquet_opendal` | `opendal` | `parquet` and `arrow` | Minimum Rust |
| --- | --- | --- | --- |
| 0.11.0 | 0.60 | 60.2 | 1.95 |
| 0.10.x | 0.59 | 59.0 | 1.91 |
| 0.9.x | 0.58 | 59.0 | 1.91 |
| 0.8.2 | 0.58 | 58.0 | 1.91 |
| 0.8.0–0.8.1 | 0.56–0.57 | 58.0 | 1.85 |

Use matching `parquet` and `arrow` versions so Parquet traits and Arrow types agree. See [upgrade.md](upgrade.md) for upgrade steps.

## Examples

Add the following dependencies to your `Cargo.toml` with the matching versions:

```toml
[dependencies]
arrow = "60.2"
futures = "0.3"
opendal = { version = "0.60", features = ["services-s3"] }
parquet = { version = "60.2", default-features = false, features = ["async", "arrow"] }
parquet_opendal = "0.11"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

```rust
use std::sync::Arc;

use arrow::array::{ArrayRef, Int64Array, RecordBatch};

use futures::StreamExt;
use opendal::{services::S3Config, Operator};
use parquet::arrow::{AsyncArrowWriter, ParquetRecordBatchStreamBuilder};
use parquet_opendal::{AsyncReader, AsyncWriter};

#[tokio::main]
async fn main() {
    let mut cfg = S3Config::default();
    cfg.access_key_id = Some("my_access_key".to_string());
    cfg.secret_access_key = Some("my_secret_key".to_string());
    cfg.endpoint = Some("my_endpoint".to_string());
    cfg.region = Some("my_region".to_string());
    cfg.bucket = "my_bucket".to_string();

    // Create a new operator
    let operator = Operator::from_config(cfg).unwrap();
    let path = "/path/to/file.parquet";

    // Create an async writer
    let writer = AsyncWriter::new(
        operator
            .writer_with(path)
            .chunk(32 * 1024 * 1024)
            .concurrent(8)
            .await
            .unwrap(),
    );

    let col = Arc::new(Int64Array::from_iter_values([1, 2, 3])) as ArrayRef;
    let to_write = RecordBatch::try_from_iter([("col", col)]).unwrap();
    let mut writer = AsyncArrowWriter::try_new(writer, to_write.schema(), None).unwrap();
    writer.write(&to_write).await.unwrap();
    writer.close().await.unwrap();

    // Merge ranges separated by up to 512 KiB, and split reads into
    // 16 MiB chunks with up to 16 concurrent requests.
    let reader = operator
        .reader_with(path)
        .gap(512 * 1024)
        .chunk(16 * 1024 * 1024)
        .concurrent(16)
        .await
        .unwrap();

    let content_len = operator.stat(path).await.unwrap().content_length();
    // Set the prefetch footer size to 512 KiB.
    let reader = AsyncReader::new(reader, content_len).with_prefetch_footer_size(512 * 1024);
    let mut stream = ParquetRecordBatchStreamBuilder::new(reader)
        .await
        .unwrap()
        .build()
        .unwrap();
    let read = stream.next().await.unwrap().unwrap();
    assert_eq!(to_write, read);
}
```

## Operators and URI registration

`parquet_opendal` does not register a storage service or URI scheme in
`OperatorRegistry`. It accepts any `opendal::Operator`, including operators
created with `Operator::new`, `Operator::from_uri`, or `Operator::via_iter`.

The `opendal` 0.60 facade registers `memory` and each service enabled through
its `services-*` Cargo features. Its default `auto-register-services` feature
runs this initialization before `main`; call `opendal::install_default()`
first when that feature is disabled or process constructors are unavailable.
With `services-s3` enabled (as in the example above), the `s3` scheme is
available:

```rust
use opendal::Operator;

fn s3_operator() -> opendal::Result<Operator> {
    opendal::install_default();
    Operator::from_uri("s3://my_bucket/path/to/root?region=us-east-1")
}
```

You can also register the enabled `s3` scheme explicitly with the released
registry API:

```rust
use opendal::OperatorRegistry;
use opendal::services::register_s3_service;

fn register_s3() {
    register_s3_service(OperatorRegistry::get());
}
```

For a service from a split OpenDAL crate, call its exported
`register_*_service(OperatorRegistry::get())` helper before using
`Operator::from_uri` or `Operator::via_iter`. Unregistered schemes return
`ErrorKind::Unsupported`.

## License and Trademarks

Licensed under the [Apache License, Version 2.0](https://github.com/opendal-contrib/parquet_opendal/blob/main/LICENSE). See [NOTICE](https://github.com/opendal-contrib/parquet_opendal/blob/main/NOTICE) for attribution.

Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.
