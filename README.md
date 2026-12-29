# parquet_opendal

[![CI](https://github.com/opendal-contrib/parquet_opendal/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/parquet_opendal/actions/workflows/ci.yml)
[![Latest Version](https://img.shields.io/crates/v/parquet_opendal.svg)](https://crates.io/crates/parquet_opendal)
[![Crate Downloads](https://img.shields.io/crates/d/parquet_opendal.svg)](https://crates.io/crates/parquet_opendal)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

`parquet_opendal` provides [`parquet`](https://crates.io/crates/parquet) async IO utilities for [Apache OpenDAL™](https://opendal.apache.org/) (community-supported).

> **Note:** This project is maintained by members of the Apache OpenDAL™ community as a community-supported integration under `opendal-contrib`. It is developed and released independently outside the Apache Software Foundation (ASF) release process. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

## Useful Links

- Repository: [github.com/opendal-contrib/parquet_opendal](https://github.com/opendal-contrib/parquet_opendal)
- Documentation: [docs.rs](https://docs.rs/parquet_opendal/)
- Upgrade notes: [upgrade.md](upgrade.md)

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

## License and Trademarks

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attribution.

Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.
