# alibaba/zvec

A lightweight, lightning-fast, in-process vector database

## features

- **Blazing Fast**: Searches billions of vectors in milliseconds.
- **Simple, Just Works**: [Install](#-installation) and start searching in seconds. Pure local, no servers, no config, no fuss.
- **Dense + Sparse Vectors**: Support dense and sparse embeddings, multi-vector queries, and a rich selection of [vector index types](https://zvec.org/en/docs/db/concepts/vector-index/#vector-index-types) that scale from memory to disk.
- **Full-Text Search (FTS)**: Native keyword-based full-text search — query string fields with natural-language or structured expressions.
- **Hybrid Search**: Fuse vector similarity, full-text search, and structured filters in a single query for precise results.
- **Durable Storage**: Write-ahead logging (WAL) guarantees persistence — data is never lost, even on process crash or power failure.
- **Concurrent Access**: Multiple processes can read the same collection simultaneously; writes are single-process exclusive.
- **Runs Anywhere**: As an in-process library, Zvec runs wherever your code runs — notebooks, servers, CLI tools, or even edge devices.

## installation

Zvec offers SDKs in multiple languages. The Zvec team maintains the official ones; community projects maintain theirs independently, so check their release notes before upgrading:

| Language | Install / Dependency | Source | Maintainer |
| --- | --- | --- | --- |
| [C / C++](https://github.com/alibaba/zvec/releases) | `#include <zvec/c_api.h>` | [c_api.h](https://github.com/alibaba/zvec/blob/main/src/include/zvec/c_api.h) | Zvec team |
| [Python](https://pypi.org/project/zvec/) | `pip install zvec` | [python/zvec](https://github.com/alibaba/zvec/tree/main/python/zvec) | Zvec team |
| [Node.js](https://www.npmjs.com/package/@zvec/zvec) | `npm install @zvec/zvec` | [zvec-node](https://github.com/zvec-ai/zvec-node) | Zvec team |
| [Go](https://pkg.go.dev/github.com/zvec-ai/zvec-go) | [Installation guide](https://github.com/zvec-ai/zvec-go#installation) | [zvec-go](https://github.com/zvec-ai/zvec-go) | Zvec team |
| [Rust](https://crates.io/crates/zvec-rust) | `cargo add zvec-rust` | [zvec-rust](https://github.com/zvec-ai/zvec-rust) | Zvec team |
| [Java](https://central.sonatype.com/artifact/org.zvec/zvec-java) | `org.zvec:zvec-java` (Maven) | [zvec-java](https://github.com/zvec-ai/zvec-java) | Zvec team |
| [Dart / Flutter](https://pub.dev/packages/zvec) | `flutter pub add zvec` | [zvec-dart](https://github.com/zvec-ai/zvec-dart) | Zvec team |
| [.NET / C#](https://www.nuget.org/packages/Zvec) | `dotnet add package Zvec` | [zvec-dotnet](https://github.com/thebitbrine/zvec-dotnet) | Community · [@thebitbrine](https://github.com/thebitbrine) |
| [.NET / C#](https://www.nuget.org/packages/ZVec.NET) | `dotnet add package ZVec.NET --prerelease` | [AdamSystems.ZVec.NET](https://github.com/ahmedSamir50/AdamSystems.ZVec.NET) | Community · [@ahmedSamir50](https://github.com/ahmedSamir50) |
| [Elixir](https://hex.pm/packages/zvex) | `{:zvex, "~> 0.4"}` | [zvex](https://github.com/edlontech/zvex) | Community · [@ycastorium](https://github.com/ycastorium) |

Building a binding for another language? Start from the C API above and open an issue — bindings live in their own repositories, and we will list yours here.

Searching code or documents? Try **[zvec-grep](https://github.com/zvec-ai/zvec-grep)** (`zg`) — a local-first search CLI that unifies ripgrep, BM25, and vector search, built for humans and AI agents.

Prefer a visual tool? Try **[Zvec Studio](https://github.com/zvec-ai/zvec-studio)** to browse data and debug queries — no code required.

### ✅ Cross-Platform Support

**Linux · macOS · Windows · Android · iOS**

Zvec supports all major platforms — from servers and desktops to mobile devices.<br>
For more details, please see the [platform support documentation](https://zvec.org/en/docs/db/platforms/).

### 🛠️ Building from Source

If you prefer to build Zvec from source, please check the [Building from Source](https://zvec.org/en/docs/db/build/) guide.

## ⚡ One-Minute Python Example

```python
import zvec

# Define collection schema
schema = zvec.CollectionSchema(
    name="example",
    vectors=zvec.VectorSchema("embedding", zvec.DataType.VECTOR_FP32, 4),
)

# Create collection
collection = zvec.create_and_open(path="./zvec_example", schema=schema)

# Insert documents
collection.insert([
    zvec.Doc(id="doc_1", vectors={"embedding": [0.1, 0.2, 0.3, 0.4]}),
    zvec.Doc(id="doc_2", vectors={"embedding": [0.2, 0.3, 0.4, 0.1]}),
])

# Search by vector similarity
results = collection.query(
    zvec.Query(field_name="embedding", vector=[0.4, 0.3, 0.3, 0.1]),
    topk=10
)

# Results: list of {'id': str, 'score': float, ...}, sorted by relevance
print(results)
```

## 📈 Performance at Scale

Zvec delivers exceptional speed and efficiency, making it ideal for demanding production workloads.

<img src="https://zvec.oss-cn-hongkong.aliyuncs.com/qps_10M.svg" width="800" alt="Zvec Performance Benchmarks" />

For detailed benchmark methodology, configurations, and complete results, please see our [Benchmarks documentation](https://zvec.org/
