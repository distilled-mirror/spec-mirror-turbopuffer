> For AI agents: Search all turbopuffer docs with https://turbopuffer.com/api/search/docs/pages?q=your+question (returns JSON with matching pages and `.md` URLs). Full page index: https://turbopuffer.com/llms.txt.

# Write documents

POST /v2/namespaces/:namespace

Creates, updates, or deletes documents.

**Upsert** (Time for the batch to be durably acknowledged by object storage. Documents are immediately available to consistent reads after this.)
- Upsert latency (512kb docs): p50=165ms, p90=248ms, p99=850ms

A `:namespace` is an isolated set of documents. A namespace is implicitly created when
the first document is inserted, or explicitly created with
[`create_namespace`](#param-create_namespace). Namespace names must match `[A-Za-z0-9-_.]{1,128}`. Requires an API key with the
[`write`](/docs/api-overview#roles) role.

Create a namespace per isolated document space instead of filtering when possible.
Large batches of writes are highly encouraged to maximize throughput and minimize cost. Write requests
can have a payload size of up to 512 MB. For more information, see [Performance](/docs/performance).

Within a namespace, documents are uniquely referred to by their ID. Document IDs are unsigned 64-bit
integers, 128-bit UUIDs, or strings up to 64 bytes.

[arch]: /architecture

## Supported operations

turbopuffer supports the following types of writes:

- [Upserts](#param-upsert_rows): creates or overwrites an entire document.
- [Patches](#param-patch_rows): updates one or more attributes of an existing document.
- [Deletes](#param-deletes): deletes an entire document by ID.
- [Conditional writes](#param-upsert_condition): upsert, patch, or delete a document only if a condition.
- [Patch by filter](#param-patch_by_filter): patches documents that match a filter.
- [Delete by filter](#param-delete_by_filter): deletes documents that match a filter.
- [Copy from namespace](#param-copy_from_namespace): copies all documents from another namespace.
- [Branch from namespace](#param-branch_from_namespace): instantly creates a copy-on-write clone of a namespace.

## Request

**upsert_rows** array

Upserts documents in a row-based format. Each row is an object with an `id` document ID,
and any number of other [attribute](/docs/schema#attributes) fields.

Existing documents with matching IDs are overwritten entirely. Use [patch_rows](#param-patch_rows) to
update only specific attributes.

A namespace may or may not have vector indexes. If it does, all documents must include all vector attributes.

Example:
```json
[
  {
    "id": 1,
    "vector": [1, 2, 3],
    "name": "foo"
  },
  {
    "id": 2,
    "vector": [4, 5, 6],
    "name": "bar"
  }
]
```

---

**upsert_columns** object

Upserts documents in a column-based format. This field is an object, where each
key is the name of a column, and each value is an array of values for that
column.

Existing documents with matching IDs are overwritten entirely. Use [patch_columns](#param-patch_columns) to
update only specific attributes.

The `id` key is required, and must contain an array of document IDs. All vector attribute columns are required if
the namespace has vector indexes. turbopuffer stores other keys as [attributes](/docs/schema#attributes).

Each column must be the same length. When a document doesn't have a value for a
given column, pass `null`.

Example:
```json
{
  "id": [1, 2],
  "vector": [[1, 2, 3], [4, 5, 6]],
  "name": ["foo", "bar"]
}
```

---

**patch_rows** array

Patches documents in a row-based format. Identical to
[`upsert_rows`](#param-upsert_rows), but instead of overwriting entire
documents, only the specified keys are written.

You can't patch vector attributes or [embedding sources](/docs/embedding)
(attributes with `embed` set). Retrieve and upsert the full document with your
changes. To have turbopuffer generate a new vector from the updated source text,
leave the target vector out of the upsert. If you set the source to `null` or an
empty string, include the target vector or the write fails.

Any patches to IDs that don't already exist in the namespace will be ignored;
patches will not create any missing documents.

Example:
```json
[
  {
    "id": 1,
    "name": "baz"
  },
  {
    "id": 2,
    "name": "qux"
  }
]
```

---

**patch_columns** object

Patches documents in a column-based format. Identical to
[`upsert_columns`](#param-upsert_columns), but instead of overwriting entire
documents, only the specified keys are written.

You can't patch vector attributes or [embedding sources](/docs/embedding)
(attributes with `embed` set). Retrieve and upsert the full documents with your
changes. In `upsert_columns`, set the target vector to `null` only for rows with
non-empty source text whose vectors you want to regenerate. Supply vectors for
the other rows.

Any patches to IDs that don't already exist in the namespace will be ignored;
patches will not create any missing documents.

Example:
```json
{
  "id": [1, 2],
  "name": ["baz", "qux"]
}
```

---

**deletes** array

Deletes documents by ID. Must be an array of document IDs.

Example:
```json
[
  1,
  2,
  3
]
```

---

**upsert_condition** object

Makes each write in [`upsert_rows`](#param-upsert_rows) and
[`upsert_columns`](#param-upsert_columns) [conditional](#conditional-writes) on the
`upsert_condition` being satisfied for the document with the corresponding ID.

The `upsert_condition` is evaluated before each write, using the current value
of the document with the matching ID.

* If the document exists and the condition is met, the write is applied (i.e.
  the document is updated).
* If the document exists and the condition is not met, the
  write is skipped.
* If the document does not exist, the write is applied unconditionally (i.e. the
  document is created).

Native embedding runs before `upsert_condition` is evaluated. If a row omits
its target vector, turbopuffer embeds the source attribute before evaluating the
condition. Embedding counts toward embedding rate limits even if the condition
skips the write. Supply the target vector to avoid native
embedding for that row.

The condition syntax matches the [`filters` parameter in the query
API](query#filtering), with an additional feature: you can reference the new value
being written using `$ref_new` references. These look like `{"$ref_new": "attr_123"}`
and can be used in place of value literals.

Example (newer timestamp):
```json
[
  "Or",
  [
    [
      "updated_at",
      "Lt",
      {
        "$ref_new": "updated_at"
      }
    ],
    ["updated_at", "Eq", null]
  ]
]
```

Example (insert if not exists):
```json
[
  "id",
  "Eq",
  null
]
```

The `newer timestamp` example ensures that each upsert is only processed if the
new document value has a newer `updated_at` timestamp than its current version.

The `insert if not exists` example ensures that each upsert only inserts new
documents, skipping any writes where a document with that ID already exists.
Since existing documents always have a non-null `id`, this condition fails for
them, while new documents are inserted unconditionally.

---

**patch_condition** object

Like `upsert_condition`, but for [`patch_rows`](#param-patch_rows) and
[`patch_columns`](#param-patch_columns).

Any patches to IDs that don't already exist in the namespace will be ignored
without evaluating the condition; patches will not create any missing documents.

Does not apply to `patch_by_filter`. Prefer this over `patch_by_filter` when
the set of IDs to conditionally patch is known ahead of time.

---

**delete_condition** object

Like `upsert_condition`, but for [`deletes`](#param-deletes).

`$ref_new` references are given a `null` value for all attributes.

Does not apply to `delete_by_filter`. Prefer this over `delete_by_filter` when
the set of IDs to conditionally delete is known ahead of time.

---

**patch_by_filter** object

You can patch documents that match a filter using [`patch_by_filter`](#patch-by-filter).
It accepts an object with two fields:
  - `filters`: a filter expression (see [query filtering](query#filtering))
  - `patch`: an object containing the the patch to apply to all documents matching the filter

If `patch_by_filter` is used in the same request as other write operations, it is applied after `delete_by_filter` but before any other write operations.

You can't patch vector attributes or [embedding sources](/docs/embedding)
(attributes with `embed` set). Retrieve and upsert the full document with your
changes. To have turbopuffer generate a new vector from the updated source text,
leave the target vector out of the upsert. If you set the source to `null` or an
empty string, include the target vector or the write fails.

Example:
```json
{
  "filters": [
    "page_id",
    "Eq",
    123
  ],
  "patch": {
    "page_id": 124
  }
}
```

---

**delete_by_filter** object

You can delete documents that match a filter using [`delete_by_filter`](#delete-by-filter).
It has the same syntax as the [`filters` parameter in the query API](query#filtering).

If `delete_by_filter` is used in the same request as other write operations,
`delete_by_filter` will be applied before the other operations. This allows you
to delete rows that match a filter before writing new row with overlapping IDs.
Note that patches to any deleted rows are ignored.

`delete_by_filter` is different from `deletes` with a `delete_condition`:

* `delete_by_filter`: searches across the namespace for any matching document
  IDs, deleting all matches that it finds.
* `delete` + `delete_condition`: only evaluates the condition on the IDs
  identified in `deletes`.

`delete_condition` does not apply to `delete_by_filter`.

Example:
```json
[
  "page_id",
  "Eq",
  123
]
```

---

**patch_by_filter_allow_partial** boolean
default: false

Allows `patch_by_filter` operations to succeed when the filter matches more than the [maximum allowed](/docs/limits) number of documents.

When set to `true`, a `patch_by_filter` will update up to the maximum allowed number of documents, and set `rows_remaining` to `true` if any additional documents could match this filter. You should issue another potentially duplicate request to
update additional matching documents.

When set to `false`, a `patch_by_filter` which matches more than the maximum allowed number of documents will *fail* and update no documents.

---

**delete_by_filter_allow_partial** boolean
default: false

Allows `delete_by_filter` operations to succeed when the filter matches more than the [maximum allowed](/docs/limits) number of documents.

When set to `true`, a `delete_by_filter` will delete up to the maximum allowed number of documents, and set `rows_remaining` to `true` if any additional documents could match this filter. You should issue another potentially duplicate request to
delete additional matching documents.

When set to `false`, a `delete_by_filter` which matches more than the maximum allowed number of documents will *fail* and update no documents.

---

**return_affected_ids** boolean
default: false

If `true`, the response will include `upserted_ids`, `patched_ids`, and
`deleted_ids` arrays containing the IDs of documents that were successfully
written.

For conditional writes and filter-based operations, only IDs for writes that
succeeded will be included.

---

**distance_metric** cosine_distance | euclidean_squared
required unless copy_from_namespace or branch_from_namespace is set or the namespace has no vector columns

The function used to calculate vector similarity. Possible values are `cosine_distance` or `euclidean_squared`.

`cosine_distance` is defined as `1 - cosine_similarity` and ranges from 0 to 2.
 Lower is better.

`euclidean_squared` is defined as `sum((x - y)^2)`. Lower is better.

**Note:** This distance metric will apply to all vector columns configured for this namespace.

---

**copy_from_namespace** string | object

Copy all documents from another namespace into this one. The destination namespace
you are copying into must be empty. The initial request currently cannot make
schema changes or contain documents.

Copying is a faster, [cheaper](#billing) alternative to re-upserting documents for backups and namespaces that share
documents. See the [cross-region backups guide](/docs/backups) for an example.
For same-region use cases, consider [`branch_from_namespace`](/docs/branching)
which completes instantly regardless of namespace size.

To copy a namespace from a different organization, region, or cloud provider, instead of providing the
namespace as a string, provide an object with the following fields:

  - `source_namespace` (string): the namespace to copy from
  - `source_api_key` (string, optional): an API key for the organization containing the source namespace. Omit to copy from the same organization as the target namespace.
  - `source_region` (string, optional): the [region](/docs/regions) of the source namespace (e.g. `"aws-us-east-1"`). Omit to copy from the same region as the target namespace. Source and destination can be in different cloud providers (e.g. `aws-us-east-1` → `gcp-us-central1`).

By default, the destination namespace will inherit the source namespace's encryption
configuration. You can optionally specify a different [encryption](#param-encryption)
for the destination namespace. This allows you to copy from a namespace with default encryption
to a namespace with customer-managed encryption, or vice-versa, or to use a different CMEK key
than the source.

By default, the destination also inherits the source's
[sharding](#param-sharding) configuration. Set `sharding` on the copy request to
override it. For example, to change shard count or to shard a previously
unsharded source. See the [sharding guide](/docs/sharding#configuration).

It is safe to copy a namespace while it is actively indexing a backlog. The copy
includes committed writes and indexing progress at the time it starts, and the
destination will continue indexing from the same point. For example, you can
copy into a namespace with more shards to increase indexing throughput.

The destination also inherits the source namespace's
[`read_only`](/docs/update-metadata#param-read_only) setting. The setting can be changed
independently on the destination after the copy completes.

For cross-region copies from a namespace with customer-managed encryption, you must explicitly specify a
destination encryption key available in the destination region.

The client libraries expose a `copy_from()` / `copyFrom()` convenience method
that wraps this parameter.

Example (basic copy):
```json
"source-namespace"
```

Example (cross-region, cross-org copy):
```json
{
  "source_namespace": "source-namespace",
  "source_api_key": "tpuf_A1...",
  "source_region": "aws-us-east-1"
}
```

See [Copy from a namespace](#copy-from-a-namespace) for a detailed example.

Copies of large namespaces can run asynchronously.
See [Asynchronous requests](/docs/api-overview#asynchronous-requests).

---

**branch_from_namespace** string

Creates an instant copy-on-write clone of the source namespace. The destination
namespace must be empty.

After branching, both namespaces are fully independent — reads, writes, queries,
and deletes on one namespace do not affect the other.

The branch inherits the source namespace's
[`read_only`](/docs/update-metadata#param-read_only) setting when it is created. It
can be changed independently afterwards.

See the [branching
guide](/docs/branching) for details, examples, and guidance on when to use
branching vs `copy_from_namespace`.

**Example:** `"source-namespace"`

---

**create_namespace** boolean
default: unset

When set to `true`, a namespace is created, even if the request writes no
documents. Creating an empty namespace requires the `id` type to be declared in
[`schema`](#param-schema). Has no effect if the namespace already exists.

When set to `false`, a namespace is never created by this write, and a 404 is
returned if the namespace does not exist. Has no effect if the namespace already
exists.

When omitted, a namespace is implicitly created by the first request that writes
documents.

Example (create an empty namespace):
```json
{
  "create_namespace": true,
  "schema": {
    "id": "string"
    // only the id type is required, but the entire schema may be specified
  }
}
```

---

**schema** object

By default, turbopuffer infers the schema from the data you write. See [Schema](/docs/schema) for every type and setting.

There are cases where you want to manually specify the schema because
turbopuffer can't automatically infer it. For example, to specify UUID types,
configure full-text search for an attribute, disable filtering for an attribute,
or enable [native embedding](/docs/embedding).

Example:
```json
{
  "permissions": "[]uuid",
  "text": {
    "type": "string",
    "full_text_search": true
  },
  "encrypted_blob": {
    "type": "string",
    "filterable": false
  }
}
```

---

**sharding** object

Partitions the namespace across multiple internal shards to scale beyond the
size limit of a single index. Can be set on the namespace's first write, or with
[`copy_from_namespace`](#param-copy_from_namespace). It cannot be changed on an
existing namespace in place.

On `copy_from_namespace`, omit `sharding` to inherit the source configuration.
Set a different `num_shards` to create a resharded copy.

See the [sharding guide](/docs/sharding) for details on when and how to use
sharding.

Contains the following fields:

- `num_shards` (integer): The number of shards to partition the namespace
  across, between 1 and 8 by default. [Contact us](/contact) to go higher
  (up to 256).

Example:
```json
{
  "num_shards": 8
}
```

---

**encryption** object
optional

Only available as part of our scale and enterprise [plans](/pricing).

Setting a [Customer Managed Encryption Key (CMEK)](/docs/encryption) will encrypt all data in a namespace using a secret coming from your cloud KMS.
Once set, all subsequent writes to this namespace will be encrypted, but data written prior to this upsert will be unaffected.

Currently, turbopuffer does not re-encrypt data when you rotate key versions, meaning old data will remain encrypted using older key versions, while fresh writes will be encrypted using the latest versions.
**Revoking old key versions will cause data loss.**
To re-encrypt your data using a more recent key, [export](/docs/export) the documents and upsert them into a new namespace,
or use [`copy_from_namespace`](#param-copy_from_namespace) with a different `encryption` key to copy to a newly encrypted namespace.

Example (GCP):
```json
{
  "mode": "customer-managed",
  "key_name": "projects/myproject/locations/us-central1/keyRings/EXAMPLE/cryptoKeys/KEYNAME"
}
```

Example (AWS):
```json
{
  "mode": "customer-managed",
  "key_name": "arn:aws:kms:us-east-1:123456789012:key/12345678-1234-1234-1234-123456789012"
}
```

---

**disable_backpressure** boolean
default: false

Disables [HTTP 429](/docs/errors#429-too-many-requests) backpressure on writes when unindexed data exceeds 2 GB or 1 million rows, whichever comes first. Useful for initial data loading or bulk updates. When disabled, strongly consistent queries return errors above these thresholds, so use [eventual consistency](/docs/query#param-consistency) instead. Eventually consistent queries search only the first 128 MiB of unindexed data.

These thresholds are measured per namespace, not per shard. A sharded namespace
has a single write-ahead log, and the limits are counted across that whole log,
starting from the indexing position of whichever shard is furthest behind.

Only supported for upserts and delete-by-id. Not supported for patch-by-id, patch-by-filter, delete-by-filter, or [conditional writes](#conditional-writes), since those operations require a strongly consistent read of existing rows.

Indexing progress can be tracked through the `unindexed_bytes` and `unindexed_rows` fields in the [metadata endpoint](/docs/metadata#responsefield-index).

Note that while data is being indexed, the following will not be updated:
- [`approx_row_count`](/docs/metadata#responsefield-approx_row_count) and [`approx_logical_bytes`](/docs/metadata#responsefield-approx_logical_bytes) in the metadata endpoint
- Namespace row counts and sizes in the dashboard

## Response

**rows_affected** number

The total number of rows affected by the write request (sum of upserted, patched, and deleted rows).

**rows_upserted** number

The number of rows upserted by the write request. Only present when [upsert_rows](#param-upsert_rows) or [upsert_columns](#param-upsert_columns) is used.

**rows_patched** number

The number of rows patched by the write request. Only present when [patch_rows](#param-patch_rows) or [patch_columns](#param-patch_columns) or [patch_by_filter](#param-patch_by_filter) is used.

When using [`patch_condition`](#param-patch_condition), this reflects only the rows where the condition was met and the patch was applied. Other patches were skipped.

**rows_deleted** number

The number of rows deleted by the write request. Only present when [deletes](#param-deletes) or [delete_by_filter](#param-delete_by_filter) is used.

When using [`delete_condition`](#param-delete_condition), this reflects only the rows where the condition was met and the deletion occurred. Other deletes were skipped.

**rows_remaining** boolean

Filter-based writes like `delete_by_filter` and `patch_by_filter` have a maximum
number of documents modified per write request. This ensures indexing and
consistent reads can keep up with writes & deletes. If this response field is
set to `true` there are more documents that match the `delete_by_filter` or
`patch_by_filter`. You should issue another potentially duplicate request to
update additional matching documents.

The [limits](/docs/limits) are currently:
- 5M documents for `delete_by_filter`
- 50k documents for `patch_by_filter`

**upserted_ids** array

The IDs of documents that were upserted. Only present when `return_affected_ids`
is `true` and at least one document was upserted.

**patched_ids** array

The IDs of documents that were patched. Only present when `return_affected_ids`
is `true` and at least one document was patched.

**deleted_ids** array

The IDs of documents that were deleted. Only present when `return_affected_ids`
is `true` and at least one document was deleted.

**billing** object

The billable resources consumed by the write. The object contains the following fields:

* `billable_logical_bytes_written` (uint): the number of logical bytes written to the namespace. Includes discounts for unfiltered attributes, but *not* the batch write discount or the `copy_from_namespace` discount.
* `query` (object, optional): query billing information when the write involves a query-like operation (for a conditional write, `patch_by_filter`, `delete_by_filter`, or a cross-region `copy_from_namespace`):
  * `billable_logical_bytes_queried` (uint): the number of logical bytes processed by queries, after the [1.28 GB minimum](/pricing) and the marginal discounts for large namespaces
  * `billable_logical_bytes_returned` (uint): the number of logical bytes returned by queries

**performance** object

The performance metrics for the write. The object currently contains the following fields, but these fields may change name, type, or meaning in the future:

* `server_total_ms` (uint): request time measured on the server, in milliseconds
* `embedding_tokens` (uint): the number of tokens embedded, only set when using a [native embedding model](/docs/embedding)
* `embedding_ms` (uint): time spent embedding text, in milliseconds, only set when using a [native embedding model](/docs/embedding)

## Examples

### Row-based writes

Row-based writes may be more convenient than column-based writes. You can pass
any combination of `upsert_rows`, `patch_rows`, `patch_by_filter`, `deletes`, and
`delete_by_filter` to the write request.

If the same document ID appears multiple times in the request, the request will
fail with an HTTP 400 error.

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-upsert-row-example-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "distance_metric": "cosine_distance",
  "upsert_rows": [
    {
      "id": 1,
      "vector": [0.1, 0.1],
      "my-string": "one",
      "my-uint": 12,
      "my-bool": true,
      "my-string-array": ["a", "b"]
    },
    {
      "id": 2,
      "vector": [0.2, 0.2],
      "my-string-array": ["b", "d"]
    }
  ],
  "patch_rows": [
    {
      "id": 3,
      "my-bool": true
    }
  ],
  "deletes": [4]
}'

# Response payload
# {
#   "status": "OK"
# }
```
```cs
// dotnet add package Turbopuffer
using System;
using System.Collections.Generic;
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient
{
    // Pick the right region: https://turbopuffer.com/docs/regions
    Region = "aws-us-west-2",
};

var ns = tpuf.Namespace("write-upsert-row-example-csharp");
// If an error occurs, this call raises a TurbopufferApiException if a retry was not successful.
await ns.Write(
    new NamespaceWriteParams
    {
        UpsertRows =
        [
            new Row()
                .Set("id", 1)
                .Set("vector", new[] { 0.1f, 0.1f })
                .Set("my-string", "one")
                .Set("my-uint", 12)
                .Set("my-bool", true)
                .Set("my-string-array", new[] { "a", "b" }),
            new Row()
                .Set("id", 2)
                .Set("vector", new[] { 0.2f, 0.2f })
                .Set("my-string-array", new[] { "b", "d" }),
        ],
        PatchRows = [new Row().Set("id", 3).Set("my-bool", true)],
        Deletes = [4L],
        DistanceMetric = DistanceMetric.CosineDistance,
    }
);
```
```go
package main

import (
	"context"
	"os"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(
		// API tokens are created in the dashboard: https://turbopuffer.com/dashboard
		option.WithAPIKey(os.Getenv("TURBOPUFFER_API_KEY")),
		option.WithRegion("aws-us-west-2"), // choose best region: https://turbopuffer.com/docs/regions
	)

	ns := tpuf.Namespace("write-upsert-row-example-go")
	// If an error occurs, this call raises an error if a retry was not successful.
	_, err := ns.Write(
		ctx,
		turbopuffer.NamespaceWriteParams{
			UpsertRows: []turbopuffer.RowParam{
				{
					"id":              1,
					"vector":          []float32{0.1, 0.1},
					"my-string":       "one",
					"my-uint":         12,
					"my-bool":         true,
					"my-string-array": []string{"a", "b"},
				},
				{
					"id":              2,
					"vector":          []float32{0.2, 0.2},
					"my-string-array": []string{"b", "d"},
				},
			},
			PatchRows: []turbopuffer.RowParam{
				{
					"id":      3,
					"my-bool": true,
				},
			},
			Deletes:        []any{4},
			DistanceMetric: turbopuffer.DistanceMetricCosineDistance,
		},
	)
	if err != nil {
		panic(err)
	}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.core.*;
import com.turbopuffer.models.namespaces.*;
import java.util.*;
import java.util.stream.*;

public class WriteUpsertRow {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("write-upsert-row-example-java");
    // If an error occurs, this call raises a TurbopufferServiceException if a retry was not successful.
    ns.write(
      NamespaceWriteParams.builder()
        .upsertRows(
          List.of(
            Row.builder()
              .put("id", 1)
              .put("vector", List.of(0.1f, 0.1f))
              .put("my-string", "one")
              .put("my-uint", 12)
              .put("my-bool", true)
              .put("my-string-array", List.of("a", "b"))
              .build(),
            Row.builder()
              .put("id", 2)
              .put("vector", List.of(0.2f, 0.2f))
              .put("my-string-array", List.of("b", "d"))
              .build()
          )
        )
        .patchRows(List.of(Row.builder().put("id", 3).put("my-bool", true).build()))
        .addDelete(4)
        .distanceMetric(DistanceMetric.COSINE_DISTANCE)
        .build()
    );
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'write-upsert-row-example-py')
# If an error occurs, this call raises a turbopuffer.APIError if a retry was not successful.
ns.write(
    upsert_rows=[
        {
            'id': 1,
            'vector': [0.1, 0.1],
            'my-string': 'one',
            'my-uint': 12,
            'my-bool': True,
            'my-string-array': ['a', 'b']
        },
        {
            'id': 2,
            'vector': [0.2, 0.2],
            'my-string-array': ['b', 'd']
        },
    ],
    patch_rows=[
        {
            'id': 3,
            'my-bool': True
        },
    ],
    deletes=[4],
    distance_metric='cosine_distance'
)
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("write-upsert-row-example-rb")
# If an error occurs, this call raises a Turbopuffer::Errors::APIError if a retry was not successful.
ns.write(
  upsert_rows: [
    {
      id: 1,
      vector: [0.1, 0.1],
      'my-string': "one",
      'my-uint': 12,
      'my-bool': true,
      'my-string-array': ["a", "b"],
    },
    {
      id: 2,
      vector: [0.2, 0.2],
      'my-string-array': ["b", "d"],
    },
  ],
  patch_rows: [
    {
      id: 3,
      'my-bool': true,
    },
  ],
  deletes: [4],
  distance_metric: "cosine_distance",
)
```
```rust
use turbopuffer::Client;
use turbopuffer::types::{DistanceMetric, Row};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("write-upsert-row-example-rs");
    // If an error occurs, this call returns a turbopuffer::Error once retries are exhausted.
    ns.write()
        .upsert_rows([
            Row::new(1)
                .vector([0.1, 0.1])
                .insert("my-string", "one")
                .insert("my-uint", 12)
                .insert("my-bool", true)
                .insert("my-string-array", ["a", "b"]),
            Row::new(2)
                .vector([0.2, 0.2])
                .insert("my-string-array", ["b", "d"]),
        ])
        .patch_rows([Row::new(3).insert("my-bool", true)])
        .deletes([4])
        .distance_metric(DistanceMetric::CosineDistance)
        .send()
        .await?;

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const ns = tpuf.namespace(`write-upsert-row-example-ts`);

await ns.write({
  upsert_rows: [
    {
      id: 1,
      vector: [0.1, 0.1],
      "my-string": "one",
      "my-uint": 12,
      "my-bool": true,
      "my-string-array": ["a", "b"],
    },
    {
      id: 2,
      vector: [0.2, 0.2],
      "my-string-array": ["b", "d"],
    }
  ],
  patch_rows: [
    {
      id: 3,
      "my-bool": true,
    }
  ],
  deletes: [4],
  distance_metric: "cosine_distance",
});
```
<!-- /multilang -->

### Configuring the schema

You can pass the [schema](/docs/schema) on writes to configure attribute types and indexing behavior yourself. You need to configure the schema in cases like these:

- **UUID** values serialized as strings can be stored in turbopuffer in an optimized format.
- Enabling **full-text search**, **regex**, **glob**, or **fuzzy** indexing for string attributes.
- **Disabling indexing/filtering** (`filterable:false`) on an attribute, for a 50% discount and improved indexing performance.

An example of (1), (2), and (3):

<!-- multilang -->
```bash
# Make a POST request using curl
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-schema-example-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "upsert_rows": [
    {"id": "769c134d-07b8-4225-954a-b6cc5ffc320c", "vector": [0.1, 0.1], "text": "the fox is quick and brown", "string": "fox", "permissions": ["ee1f7c89-a3aa-43c1-8941-c987ee03e7bc", "95cdf8be-98a9-4061-8eeb-2702b6bbcb9e"]}
  ],
  "distance_metric": "cosine_distance",
  "schema": {
    "id": "uuid",
    "text": {
      "type": "string",
      "full_text_search": true
    },
    "permissions": {
      "type": "[]uuid"
    }
  }
}'

# Response payload
# {
#   "status": "OK"
# }
```
```cs
// dotnet add package Turbopuffer
using System;
using System.Collections.Generic;
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient
{
    // Pick the right region: https://turbopuffer.com/docs/regions
    Region = "aws-us-west-2",
};

var ns = tpuf.Namespace("write-schema-example-csharp");

await ns.Write(
    new NamespaceWriteParams
    {
        UpsertRows =
        [
            new Row()
                .Set("id", "769c134d-07b8-4225-954a-b6cc5ffc320c")
                .Set("vector", new[] { 0.1f, 0.1f })
                .Set("text", "the fox is quick and brown")
                .Set("string", "fox")
                .Set(
                    "permissions",
                    new[]
                    {
                        "ee1f7c89-a3aa-43c1-8941-c987ee03e7bc",
                        "95cdf8be-98a9-4061-8eeb-2702b6bbcb9e",
                    }
                ),
        ],
        DistanceMetric = DistanceMetric.CosineDistance,
        Schema = new Dictionary<string, AttributeSchemaConfig>
        {
            ["id"] = new AttributeSchemaConfig { Type = "uuid" },
            ["text"] = new AttributeSchemaConfig
            {
                Type = "string",
                // Sets filterable(false), and enables FTS with default settings
                FullTextSearch = true,
            },
            ["permissions"] = new AttributeSchemaConfig
            {
                Type = "[]uuid", // otherwise inferred as slower/more expensive []string
            },
        },
    }
);
```
```go
package main

import (
	"context"
	"os"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(
		option.WithRegion("aws-us-west-2"), // choose best region: https://turbopuffer.com/docs/regions
	)

	ns := tpuf.Namespace("write-schema-example-go")

	_, err := ns.Write(
		ctx,
		turbopuffer.NamespaceWriteParams{
			UpsertRows: []turbopuffer.RowParam{
				{
					"id":          "769c134d-07b8-4225-954a-b6cc5ffc320c",
					"vector":      []float32{0.1, 0.1},
					"text":        "the fox is quick and brown",
					"string":      "fox",
					"permissions": []string{"ee1f7c89-a3aa-43c1-8941-c987ee03e7bc", "95cdf8be-98a9-4061-8eeb-2702b6bbcb9e"},
				},
			},
			DistanceMetric: turbopuffer.DistanceMetricCosineDistance,
			Schema: map[string]turbopuffer.AttributeSchemaParam{
				"id": turbopuffer.AttributeSchemaParamAttributeSchemaConfig("uuid"),
				"text": {AttributeSchemaConfig: &turbopuffer.AttributeSchemaConfigParam{
					Type: "string",
					// sets filterable: false, and enables FTS with default settings
					FullTextSearch: &turbopuffer.FullTextSearchConfigParam{},
				}},
				// Otherwise inferred as slower/more expensive []string
				"permissions": turbopuffer.AttributeSchemaParamAttributeSchemaConfig("[]uuid"),
			},
		},
	)
	if err != nil {
		panic(err)
	}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.models.namespaces.*;
import java.util.*;

public class WriteSchema {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("write-schema-example-java");

    ns.write(
      NamespaceWriteParams.builder()
        .addUpsertRow(
          Row.builder()
            .put("id", "769c134d-07b8-4225-954a-b6cc5ffc320c")
            .put("vector", List.of(0.1f, 0.1f))
            .put("text", "the fox is quick and brown")
            .put("string", "fox")
            .put(
              "permissions",
              List.of(
                "ee1f7c89-a3aa-43c1-8941-c987ee03e7bc",
                "95cdf8be-98a9-4061-8eeb-2702b6bbcb9e"
              )
            )
            .build()
        )
        .distanceMetric(DistanceMetric.COSINE_DISTANCE)
        .schema(
          Schema.builder()
            .put("id", AttributeSchemaConfig.builder().type("uuid").build())
            .put(
              "text",
              AttributeSchemaConfig.builder()
                .type("string")
                // Sets filterable(false), and enables FTS with default settings
                .fullTextSearch(FullTextSearchConfig.defaults())
                .build()
            )
            .put(
              "permissions",
              AttributeSchemaConfig.builder()
                .type("[]uuid") // otherwise inferred as slower/more expensive []string
                .build()
            )
            .build()
        )
        .build()
    );
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'write-schema-example-py')

ns.write(
    upsert_rows=[
        {
            'id': "769c134d-07b8-4225-954a-b6cc5ffc320c",
            'vector': [0.1, 0.1],
            'text': 'the fox is quick and brown',
            'string': 'fox',
            'permissions': ['ee1f7c89-a3aa-43c1-8941-c987ee03e7bc', '95cdf8be-98a9-4061-8eeb-2702b6bbcb9e']
        },
    ],
    distance_metric='cosine_distance',
    schema={
        'id': 'uuid',
        'text': {
            'type': 'string',
            'full_text_search': True # sets filterable: false, and enables FTS with default settings
        },
        'permissions': {
            'type': '[]uuid', # otherwise inferred as slower/more expensive []string
        }
    }
)
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("write-schema-example-rb")

ns.write(
  upsert_rows: [
    {
      id: "769c134d-07b8-4225-954a-b6cc5ffc320c",
      vector: [0.1, 0.1],
      text: "the fox is quick and brown",
      string: "fox",
      permissions: ["ee1f7c89-a3aa-43c1-8941-c987ee03e7bc", "95cdf8be-98a9-4061-8eeb-2702b6bbcb9e"],
    },
  ],
  distance_metric: "cosine_distance",
  schema: {
    id: "uuid",
    text: {
      type: "string",
      full_text_search: true, # sets filterable: false, and enables FTS with default settings
    },
    permissions: {
      type: "[]uuid", # otherwise inferred as slower/more expensive []string
    },
  },
)
```
```rust
use turbopuffer::Client;
use turbopuffer::types::{AttributeSchemaConfig, DistanceMetric, Row};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("write-schema-example-rs");

    ns.write()
        .upsert_rows([Row::new("769c134d-07b8-4225-954a-b6cc5ffc320c")
            .vector([0.1, 0.1])
            .insert("text", "the fox is quick and brown")
            .insert("string", "fox")
            .insert(
                "permissions",
                [
                    "ee1f7c89-a3aa-43c1-8941-c987ee03e7bc",
                    "95cdf8be-98a9-4061-8eeb-2702b6bbcb9e",
                ],
            )])
        .distance_metric(DistanceMetric::CosineDistance)
        .schema([
            ("id", AttributeSchemaConfig::new("uuid")),
            (
                "text",
                // Sets filterable: false, and enables FTS with default settings
                AttributeSchemaConfig::new("string").full_text_search(true),
            ),
            // Otherwise inferred as slower/more expensive []string
            ("permissions", AttributeSchemaConfig::new("[]uuid")),
        ])
        .send()
        .await?;

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const ns = tpuf.namespace(`write-schema-example-ts`);

await ns.write({
  upsert_rows: [
    {
      id: "769c134d-07b8-4225-954a-b6cc5ffc320c",
      vector: [0.1, 0.1],
      text: "the fox is quick and brown",
      string: "fox",
      permissions: ["ee1f7c89-a3aa-43c1-8941-c987ee03e7bc", "95cdf8be-98a9-4061-8eeb-2702b6bbcb9e"],
    },
  ],
  distance_metric: "cosine_distance",
  schema: {
    id: "uuid",
    text: {
      type: "string",
      full_text_search: true, // sets filterable: false, and enables FTS with default settings
    },
    permissions: {
      type: "[]uuid", // otherwise inferred as slower/more expensive []string
    },
  },
});
```
<!-- /multilang -->

### Column-based writes

Bulk document operations should use a column-oriented layout for best
performance. You can pass any combination of `upsert_columns`, `patch_columns`,
`deletes`, and `delete_by_filter` to the write request.

If the same document ID appears multiple times in the request, the request will
fail with an HTTP 400 error.

<!-- multilang -->
```bash
# Make a POST request using curl
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-upsert-columns-example-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "upsert_columns": {
    "id": [1, 2, 3, 4],
    "vector": [[0.1, 0.1], [0.2, 0.2], [0.3, 0.3], [0.4, 0.4]],
    "my-string": ["one", null, "three", "four"],
    "my-uint": [12, null, 84, 39],
    "my-bool": [true, null, false, true],
    "my-string-array": [["a", "b"], ["b", "d"], [], ["c"]]
  },
  "patch_columns": {
    "id": [5, 6],
    "my-bool": [true, false]
  },
  "deletes": [7, 8],
  "distance_metric": "cosine_distance"
 }'

# Response payload
# {
#   "status": "OK"
# }
```
```cs
// dotnet add package Turbopuffer
using System;
using System.Collections.Generic;
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient
{
    // Pick the right region: https://turbopuffer.com/docs/regions
    Region = "aws-us-west-2",
};

var ns = tpuf.Namespace("write-upsert-columns-example-csharp");
// If an error occurs, this call raises a TurbopufferApiException if a retry was not successful.
await ns.Write(
    new NamespaceWriteParams
    {
        UpsertColumns = new Columns()
            .SetColumn("id", new[] { 1, 2, 3, 4 })
            .SetColumn(
                "vector",
                new[]
                {
                    new[] { 0.1f, 0.1f },
                    new[] { 0.2f, 0.2f },
                    new[] { 0.3f, 0.3f },
                    new[] { 0.4f, 0.4f },
                }
            )
            // For columns that contain nulls, use a nullable element type
            // (null = no value).
            .SetColumn("my-string", new[] { "one", null, "three", "four" })
            .SetColumn("my-uint", new uint?[] { 12, null, 84, 39 })
            .SetColumn("my-bool", new bool?[] { true, null, false, true })
            .SetColumn(
                "my-string-array",
                new string[][]
                {
                    new string[] { "a", "b" },
                    new string[] { "b", "d" },
                    Array.Empty<string>(),
                    new string[] { "c" },
                }
            ),
        PatchColumns = new Columns()
            .SetColumn("id", new[] { 5, 6 })
            .SetColumn("my-bool", new[] { true, false }),
        Deletes = [7L, 8L],
        DistanceMetric = DistanceMetric.CosineDistance,
    }
);
```
```go
package main

import (
	"context"
	"os"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(
		// API tokens are created in the dashboard: https://turbopuffer.com/dashboard
		option.WithAPIKey(os.Getenv("TURBOPUFFER_API_KEY")),
		option.WithRegion("aws-us-west-2"), // choose best region: https://turbopuffer.com/docs/regions
	)

	ns := tpuf.Namespace("write-upsert-columns-example-go")
	// If an error occurs, this call raises an error if a retry was not successful.
	_, err := ns.Write(
		ctx,
		turbopuffer.NamespaceWriteParams{
			UpsertColumns: map[string][]any{
				"id":              {1, 2, 3, 4},
				"vector":          {[]float32{0.1, 0.1}, []float32{0.2, 0.2}, []float32{0.3, 0.3}, []float32{0.4, 0.4}},
				"my-string":       {"one", nil, "three", "four"},
				"my-uint":         {12, nil, 84, 39},
				"my-bool":         {true, nil, false, true},
				"my-string-array": {[]string{"a", "b"}, []string{"b", "d"}, []string{}, []string{"c"}},
			},
			PatchColumns: map[string][]any{
				"id":      {5, 6},
				"my-bool": {true, false},
			},
			Deletes:        []any{7, 8},
			DistanceMetric: turbopuffer.DistanceMetricCosineDistance,
		},
	)
	if err != nil {
		panic(err)
	}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.core.*;
import com.turbopuffer.models.namespaces.*;
import java.util.*;
import java.util.stream.*;

public class WriteUpsertColumns {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("write-upsert-columns-example-java");
    // If an error occurs, this call raises a TurbopufferServiceException if a retry was not successful.
    ns.write(
      NamespaceWriteParams.builder()
        .upsertColumns(
          Columns.builder()
            .put("id", List.of(1, 2, 3, 4))
            .put(
              "vector",
              List.of(
                List.of(0.1f, 0.1f),
                List.of(0.2f, 0.2f),
                List.of(0.3f, 0.3f),
                List.of(0.4f, 0.4f)
              )
            )
            .put("my-string", List.of("one", Optional.empty(), "three", "four"))
            .put("my-uint", List.of(12, Optional.empty(), 84, 39))
            .put("my-bool", List.of(true, Optional.empty(), false, true))
            .put(
              "my-string-array",
              List.of(List.of("a", "b"), List.of("b", "d"), List.of(), List.of("c"))
            )
            .build()
        )
        .patchColumns(
          Columns.builder().put("id", List.of(5, 6)).put("my-bool", List.of(true, false)).build()
        )
        .deletes(List.of(7, 8))
        .distanceMetric(DistanceMetric.COSINE_DISTANCE)
        .build()
    );
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'write-upsert-columns-example-py')
# If an error occurs, this call raises a turbopuffer.APIError if a retry was not successful.
ns.write(
    upsert_columns={
        'id': [1, 2, 3, 4],
        'vector': [[0.1, 0.1], [0.2, 0.2], [0.3, 0.3], [0.4, 0.4]],
        'my-string': ['one', None, 'three', 'four'],
        'my-uint': [12, None, 84, 39],
        'my-bool': [True, None, False, True],
        'my-string-array': [['a', 'b'], ['b', 'd'], [], ['c']]
    },
    patch_columns={
        'id': [5, 6],
        'my-bool': [True, False],
    },
    deletes=[7, 8],
    distance_metric='cosine_distance'
)
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("write-upsert-columns-example-rb")
# If an error occurs, this call raises a Turbopuffer::Errors::APIError if a retry was not successful.
ns.write(
  upsert_columns: {
    id: [1, 2, 3, 4],
    vector: [[0.1, 0.1], [0.2, 0.2], [0.3, 0.3], [0.4, 0.4]],
    'my-string': ["one", nil, "three", "four"],
    'my-uint': [12, nil, 84, 39],
    'my-bool': [true, nil, false, true],
    'my-string-array': [["a", "b"], ["b", "d"], [], ["c"]],
  },
  patch_columns: {
    id: [5, 6],
    'my-bool': [true, false],
  },
  deletes: [7, 8],
  distance_metric: "cosine_distance",
)
```
```rust
use turbopuffer::Client;
use turbopuffer::types::{Columns, DistanceMetric};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("write-upsert-columns-example-rs");
    // If an error occurs, this call returns a turbopuffer::Error once retries are exhausted.
    ns.write()
        .upsert_columns(
            Columns::new([1, 2, 3, 4])
                .vector([[0.1, 0.1], [0.2, 0.2], [0.3, 0.3], [0.4, 0.4]])
                // None leaves the attribute unset for that document.
                .insert(
                    "my-string",
                    [Some("one"), None, Some("three"), Some("four")],
                )
                .insert("my-uint", [Some(12), None, Some(84), Some(39)])
                .insert("my-bool", [Some(true), None, Some(false), Some(true)])
                .insert(
                    "my-string-array",
                    [vec!["a", "b"], vec!["b", "d"], vec![], vec!["c"]],
                ),
        )
        .patch_columns(Columns::new([5, 6]).insert("my-bool", [true, false]))
        .deletes([7, 8])
        .distance_metric(DistanceMetric::CosineDistance)
        .send()
        .await?;

    Ok(())
}
```
```typescript
// $ npm install @turbopuffer/turbopuffer
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  // API tokens are created in the dashboard: https://turbopuffer.com/dashboard
  apiKey: process.env.TURBOPUFFER_API_KEY,
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const ns = tpuf.namespace(`write-upsert-columns-example-ts`);

await ns.write({
  upsert_columns: {
    id: [1, 2, 3, 4],
    vector: [[0.1, 0.1], [0.2, 0.2], [0.3, 0.3], [0.4, 0.4]],
    "my-string": ["one", null, "three", "four"],
    "my-uint": [12, null, 84, 39],
    "my-bool": [true, null, false, true],
    "my-string-array": [["a", "b"], ["b", "d"], [], ["c"]],
  },
  patch_columns: {
    id: [5, 6],
    "my-bool": [true, false],
  },
  deletes: [7, 8],
  distance_metric: "cosine_distance",
});
```
<!-- /multilang -->

### Conditional writes

To make writes conditional, use the `upsert_condition`, `patch_condition`, and
`delete_condition` parameters. These let you specify a condition that must be
satisfied for the write operation to each document to proceed.

Conditional deletes are distinct from [`delete_by_filter`](#delete-by-filter),
which should be used when the set of IDs to conditionally delete is not known
ahead of time.

Conditions are evaluated before each write, using the current value of the
document with the matching ID.

* If the document exists and the condition is met, the write is applied.
* If the document exists and the condition is not met, the write is skipped.
* If the document does not exist, the write is applied unconditionally for
  upserts and skipped unconditionally for patches and deletes.

The operation will return the actual number of documents written (upserted,
patched, or deleted).

Internally, the operation performs a query (one per batch) to determine which
documents match the condition. If the condition is not met, the write is
skipped. Native embedding rate limits also apply when turbopuffer generates a vector before evaluating the
condition.

The condition syntax matches the [`filters` parameter in the query
API](query#filtering), with an additional feature: you can reference the new value
being written using `$ref_new` references. These look like `{"$ref_new": "attr_123"}`
and can be used in place of value literals. This allows the condition to vary by
document in a multi-document write request.

Two common patterns:

* **Version checks**: Set `upsert_condition` to `["version", "Lt", {"$ref_new": "version"}]`
  to only apply writes when the new document has a higher version than the existing one.
* **Insert if not exists**: Set `upsert_condition` to `["id", "Eq", null]` to only
  insert documents that don't already exist. Since existing documents always have
  a non-null `id`, this condition fails for existing documents (skipping the write),
  while new documents are inserted unconditionally.

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-conditional-example-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "upsert_rows": [
    {
      "id": 101,
      "vector": [0.2, 0.8],
      "title": "LISP Guide for Beginners (draft_v2)",
      "version": 2
    },
    {
      "id": 102,
      "vector": [0.4, 0.4],
      "title": "AI for Practitioners (final)",
      "version": 5
    }
  ],
  "distance_metric": "cosine_distance"
}'

# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-conditional-example-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "upsert_rows": [
    {
      "id": 101,
      "vector": [0.2, 0.8],
      "title": "LISP Guide for Beginners (final)",
      "version": 3
    },
    {
      "id": 102,
      "vector": [0.4, 0.4],
      "title": "AI for Practitioners (draft_v4)",
      "version": 4
    },
    {
      "id": 103,
      "vector": [0.6, 0.8],
      "title": "Database Internals (draft_v1)",
      "version": 1
    }
  ],
  "upsert_condition": [
    "version",
    "Lt",
    {"$ref_new": "version"}
  ],
  "distance_metric": "cosine_distance"
}'

# Response payload
# {
#   "status": "OK",
#   "message": "documents committed successfully",
#   "rows_affected": 2
# }
```
```cs
// dotnet add package Turbopuffer
using System;
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient
{
    // Pick the right region: https://turbopuffer.com/docs/regions
    Region = "aws-us-west-2",
};

var ns = tpuf.Namespace("write-conditional-example-csharp");

await ns.Write(
    new NamespaceWriteParams
    {
        UpsertRows =
        [
            new Row()
                .Set("id", 101)
                .Set("vector", new[] { 0.2f, 0.8f })
                .Set("title", "LISP Guide for Beginners (draft_v2)")
                .Set("version", 2),
            new Row()
                .Set("id", 102)
                .Set("vector", new[] { 0.4f, 0.4f })
                .Set("title", "AI for Practitioners (final)")
                .Set("version", 5),
        ],
        DistanceMetric = DistanceMetric.CosineDistance,
    }
);

// Conditionally upsert documents with news title, making sure no version
// regression occurs.
var writeResult = await ns.Write(
    new NamespaceWriteParams
    {
        UpsertRows =
        [
            new Row()
                .Set("id", 101)
                .Set("vector", new[] { 0.2f, 0.8f })
                .Set("title", "LISP Guide for Beginners (final)")
                .Set("version", 3),
            new Row()
                .Set("id", 102)
                .Set("vector", new[] { 0.4f, 0.4f })
                .Set("title", "AI for Practitioners (draft_v4)")
                .Set("version", 4),
            new Row()
                .Set("id", 103)
                .Set("vector", new[] { 0.6f, 0.8f })
                .Set("title", "Database Internals (draft_v1)")
                .Set("version", 1),
        ],
        UpsertCondition = Filter.Lt("version", Expr.RefNew("version")),
        DistanceMetric = DistanceMetric.CosineDistance,
    }
);
Console.WriteLine(writeResult.RowsAffected); // 2

var queryResult = await ns.Query(
    new NamespaceQueryParams
    {
        OrderBy = RankBy.Attribute("id", RankByAttributeOrder.ASC),
        Limit = 10,
        IncludeAttributes = true,
    }
);
foreach (var row in queryResult.GetRows())
{
    Console.WriteLine(row);
}
```
```go
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(
		option.WithRegion("aws-us-west-2"), // choose best region: https://turbopuffer.com/docs/regions
	)

	ns := tpuf.Namespace("write-conditional-example-go")

	_, err := ns.Write(
		ctx,
		turbopuffer.NamespaceWriteParams{
			UpsertRows: []turbopuffer.RowParam{
				{
					"id":      101,
					"vector":  []float32{0.2, 0.8},
					"title":   "LISP Guide for Beginners (draft_v2)",
					"version": 2,
				},
				{
					"id":      102,
					"vector":  []float32{0.4, 0.4},
					"title":   "AI for Practitioners (final)",
					"version": 5,
				},
			},
			DistanceMetric: turbopuffer.DistanceMetricCosineDistance,
		},
	)
	if err != nil {
		panic(err)
	}

	// Conditionally upsert documents with news title, making sure no version
	// regression occurs.
	res, err := ns.Write(
		ctx,
		turbopuffer.NamespaceWriteParams{
			UpsertRows: []turbopuffer.RowParam{
				{
					"id":      101,
					"vector":  []float32{0.2, 0.8},
					"title":   "LISP Guide for Beginners (final)",
					"version": 3,
				},
				{
					"id":      102,
					"vector":  []float32{0.4, 0.4},
					"title":   "AI for Practitioners (draft_v4)",
					"version": 4,
				},
				{
					"id":      103,
					"vector":  []float32{0.6, 0.8},
					"title":   "Database Internals (draft_v1)",
					"version": 1,
				},
			},
			UpsertCondition: turbopuffer.NewFilterLt("version", turbopuffer.NewExprRefNew("version")),
		},
	)
	if err != nil {
		panic(err)
	}
	fmt.Println("Rows affected:", res.RowsAffected) // 2

	results, err := ns.Query(ctx, turbopuffer.NamespaceQueryParams{
		Limit: turbopuffer.LimitParam{
			Total: 1000,
		},
		IncludeAttributes: turbopuffer.IncludeAttributesParam{Bool: turbopuffer.Bool(true)},
	})
	if err != nil {
		panic(err)
	}
	fmt.Print(turbopuffer.PrettyPrint(results.Rows))
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.models.namespaces.*;
import java.util.*;

public class WriteConditional {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("write-conditional-example-java");

    ns.write(
      NamespaceWriteParams.builder()
        .upsertRows(
          List.of(
            Row.builder()
              .put("id", 101)
              .put("vector", List.of(0.2, 0.8))
              .put("title", "LISP Guide for Beginners (draft_v2)")
              .put("version", 2)
              .build(),
            Row.builder()
              .put("id", 102)
              .put("vector", List.of(0.4, 0.4))
              .put("title", "AI for Practitioners (final)")
              .put("version", 5)
              .build()
          )
        )
        .distanceMetric(DistanceMetric.COSINE_DISTANCE)
        .build()
    );

    // Conditionally upsert documents with news title, making sure no version
    // regression occurs.
    var writeResult = ns.write(
      NamespaceWriteParams.builder()
        .upsertRows(
          List.of(
            Row.builder()
              .put("id", 101)
              .put("vector", List.of(0.2, 0.8))
              .put("title", "LISP Guide for Beginners (final)")
              .put("version", 3)
              .build(),
            Row.builder()
              .put("id", 102)
              .put("vector", List.of(0.4, 0.4))
              .put("title", "AI for Practitioners (draft_v4)")
              .put("version", 4)
              .build(),
            Row.builder()
              .put("id", 103)
              .put("vector", List.of(0.6, 0.8))
              .put("title", "Database Internals (draft_v1)")
              .put("version", 1)
              .build()
          )
        )
        .upsertCondition(Filter.lt("version", Expr.refNew("version")))
        .distanceMetric(DistanceMetric.COSINE_DISTANCE)
        .build()
    );
    System.out.println(writeResult.rowsAffected()); // 2

    var queryResult = ns.query(
      NamespaceQueryParams.builder()
        .orderBy(RankBy.attribute("id", RankByAttributeOrder.ASC))
        .limit(10)
        .includeAttributes(true)
        .build()
    );
    System.out.println(queryResult.rows().get());
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'write-conditional-example-py')

ns.write(
    upsert_rows=[
        {
            'id': 101,
            'vector': [0.2, 0.8],
            'title': 'LISP Guide for Beginners (draft_v2)',
            'version': 2
        },
        {
            'id': 102,
            'vector': [0.4, 0.4],
            'title': 'AI for Practitioners (final)',
            'version': 5
        }
    ],
    distance_metric='cosine_distance'
)

# Conditionally upsert documents with news title, making sure no version
# regression occurs.
result = ns.write(
    upsert_rows=[
        {
            'id': 101,
            'vector': [0.2, 0.8],
            'title': 'LISP Guide for Beginners (final)',
            'version': 3
        },
        {
            'id': 102,
            'vector': [0.4, 0.4],
            'title': 'AI for Practitioners (draft_v4)',
            'version': 4
        },
        {
            'id': 103,
            'vector': [0.6, 0.8],
            'title': 'Database Internals (draft_v1)',
            'version': 1
        }
    ],
    upsert_condition=('version', 'Lt', {'$ref_new': 'version'}),
    distance_metric='cosine_distance'
)
print(result.rows_affected) # 2

results = ns.query(limit=10, include_attributes=True)
print(results.rows)
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("write-conditional-example-rb")

ns.write(
  upsert_rows: [
    {
      id: 101,
      vector: [0.2, 0.8],
      title: "LISP Guide for Beginners (draft_v2)",
      version: 2,
    },
    {
      id: 102,
      vector: [0.4, 0.4],
      title: "AI for Practitioners (final)",
      version: 5,
    },
  ],
  distance_metric: "cosine_distance",
)

# Conditionally upsert documents with news title, making sure no version
# regression occurs.
result = ns.write(
  upsert_rows: [
    {
      id: 101,
      vector: [0.2, 0.8],
      title: "LISP Guide for Beginners (final)",
      version: 3,
    },
    {
      id: 102,
      vector: [0.4, 0.4],
      title: "AI for Practitioners (draft_v4)",
      version: 4,
    },
    {
      id: 103,
      vector: [0.6, 0.8],
      title: "Database Internals (draft_v1)",
      version: 1,
    },
  ],
  upsert_condition: [
    "version",
    "Lt",
    { '$ref_new': "version" },
  ],
  distance_metric: "cosine_distance",
)
puts result.rows_affected # 2

results = ns.query(limit: 10, include_attributes: true)
puts results.rows
```
```rust
use turbopuffer::Client;
use turbopuffer::serde_json;
use turbopuffer::types::{DistanceMetric, ExprRefNew, Filter, RankBy, RankByAttributeOrder, Row};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("write-conditional-example-rs");

    ns.write()
        .upsert_rows([
            Row::new(101)
                .vector([0.2, 0.8])
                .insert("title", "LISP Guide for Beginners (draft_v2)")
                .insert("version", 2),
            Row::new(102)
                .vector([0.4, 0.4])
                .insert("title", "AI for Practitioners (final)")
                .insert("version", 5),
        ])
        .distance_metric(DistanceMetric::CosineDistance)
        .send()
        .await?;

    // Conditionally upsert documents with new titles, making sure no version
    // regression occurs.
    let result = ns
        .write()
        .upsert_rows([
            Row::new(101)
                .vector([0.2, 0.8])
                .insert("title", "LISP Guide for Beginners (final)")
                .insert("version", 3),
            Row::new(102)
                .vector([0.4, 0.4])
                .insert("title", "AI for Practitioners (draft_v4)")
                .insert("version", 4),
            Row::new(103)
                .vector([0.6, 0.8])
                .insert("title", "Database Internals (draft_v1)")
                .insert("version", 1),
        ])
        .upsert_condition(Filter::lt("version", ExprRefNew::new("version")))
        .distance_metric(DistanceMetric::CosineDistance)
        .send()
        .await?;
    println!("{}", result.rows_affected); // 2

    let results = ns
        .query()
        .order_by(RankBy::attribute("id", RankByAttributeOrder::Asc))
        .limit(10)
        .include_attributes(true)
        .send()
        .await?;
    println!("{}", serde_json::to_string_pretty(&results.rows)?);

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const ns = tpuf.namespace(`write-conditional-example-ts`);

await ns.write({
  upsert_rows: [
    {
      id: 101,
      vector: [0.2, 0.8],
      title: "LISP Guide for Beginners (draft_v2)",
      version: 2,
    },
    {
      id: 102,
      vector: [0.4, 0.4],
      title: "AI for Practitioners (final)",
      version: 5,
    },
  ],
  distance_metric: "cosine_distance",
});

// Conditionally upsert documents with news title, making sure no version
// regression occurs.
const writeResult = await ns.write({
  upsert_rows: [
    {
      id: 101,
      vector: [0.2, 0.8],
      title: "LISP Guide for Beginners (final)",
      version: 3,
    },
    {
      id: 102,
      vector: [0.4, 0.4],
      title: "AI for Practitioners (draft_v4)",
      version: 4,
    },
    {
      id: 103,
      vector: [0.6, 0.8],
      title: "Database Internals (draft_v1)",
      version: 1,
    },
  ],
  upsert_condition: [
    "version",
    "Lt",
    { $ref_new: "version" },
  ],
  distance_metric: "cosine_distance",
});
console.log(writeResult.rows_affected); // 2

const results = await ns.query({
  order_by: [
    "id",
    "asc",
  ],
  limit: 10,
});
console.log(results.rows!.length); // 3
```
<!-- /multilang -->

### Delete by ID

To delete documents whose IDs you know, pass them in [`deletes`](#param-deletes).

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-delete-example-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"deletes": [2, 3]}'
```
```cs
// dotnet add package Turbopuffer
using System;
using System.Collections.Generic;
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient
{
    // Pick the right region: https://turbopuffer.com/docs/regions
    Region = "aws-us-west-2",
};

var ns = tpuf.Namespace("write-delete-example-csharp");

// If an error occurs, this call raises a TurbopufferApiException if a retry was
// not successful.
await ns.Write(new NamespaceWriteParams { Deletes = [1L, 2L] });
```
```go
package main

import (
	"context"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(
		option.WithRegion("aws-us-west-2"), // choose best region: https://turbopuffer.com/docs/regions
	)

	ns := tpuf.Namespace("write-delete-example-go")

	// If an error occurs, this call raises an error if a retry was not successful.
	if _, err := ns.Write(
		ctx,
		turbopuffer.NamespaceWriteParams{
			Deletes: []any{2, 3},
		},
	); err != nil {
		panic(err)
	}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.models.namespaces.*;
import java.util.*;

public class WriteDelete {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("write-delete-example-java");

    // If an error occurs, this call raises a TurbopufferServiceException if a retry was
    // not successful.
    ns.write(NamespaceWriteParams.builder().addDelete(1).addDelete(2).build());
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'write-delete-example-py')
# If an error occurs, this call raises a turbopuffer.APIError if a retry was not successful.
ns.write(deletes=[2, 3])
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("write-delete-example-rb")
# If an error occurs, this call raises a Turbopuffer::Errors::APIError if a retry was not successful.
ns.write(deletes: [2, 3])
```
```rust
use turbopuffer::Client;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("write-delete-example-rs");
    let result = ns.write().deletes([2, 3]).send().await?;
    println!("{}", result.rows_affected); // 2

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

// Instantiate an object to work with a namespace
const ns = tpuf.namespace(`write-delete-example-ts`);
await ns.write({ deletes: [2, 3] });
```
<!-- /multilang -->

### Delete by filter

To delete documents that match a filter, use `delete_by_filter`. This operation will return
the actual number of documents removed.

The operation internally issues a query to determine which documents to
delete.

If `delete_by_filter` is used in the same request as other write operations,
`delete_by_filter` will be applied before the other operations. This allows you
to delete rows that match a filter before writing new row with overlapping IDs.
Note that patches to any deleted rows are ignored.

`delete_by_filter` has the same syntax as the [`filters` parameter in the query API](query#filtering).

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-delete-by-filter-example-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "upsert_rows": [
    {"id": 101, "vector": [0.2, 0.8], "title": "LISP Guide for Beginners", "views": 10},
    {"id": 102, "vector": [0.4, 0.4], "title": "AI for Practitioners", "views": 2500}
  ],
  "distance_metric": "cosine_distance"
}'

# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-delete-by-filter-example-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "delete_by_filter": [
    "And",
    [
      ["title", "IGlob", "*guide*"],
      ["views", "Lte", 1000]
    ]
  ]
}'

# Response payload
# {
#   "status": "OK",
#   "message": "documents committed successfully",
#   "rows_affected": 1 // number of rows that were deleted
# }
```
```cs
// dotnet add package Turbopuffer
using System;
using System.Collections.Generic;
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient
{
    // Pick the right region: https://turbopuffer.com/docs/regions
    Region = "aws-us-west-2",
};

var ns = tpuf.Namespace("write-delete-by-filter-example-csharp");

// Delete posts with titles that include the word "guide"
// and have 1000 or less views
var writeResult = await ns.Write(
    new NamespaceWriteParams
    {
        DeleteByFilter = Filter.And(Filter.IGlob("title", "*guide*"), Filter.Lte("views", 1000)),
    }
);
Console.WriteLine(writeResult.RowsAffected); // 1

var queryResult = await ns.Query(
    new NamespaceQueryParams
    {
        AggregateBy = new Dictionary<string, AggregateBy>
        {
            ["count"] = AggregateBy.Count("id"),
        },
    }
);
var aggregations = queryResult.GetAggregations();
Console.WriteLine(aggregations["count"]); // 1
```
```go
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(
		option.WithRegion("aws-us-west-2"), // choose best region: https://turbopuffer.com/docs/regions
	)

	ns := tpuf.Namespace("write-delete-by-filter-example-go")

	_, err := ns.Write(
		ctx,
		turbopuffer.NamespaceWriteParams{
			UpsertRows: []turbopuffer.RowParam{
				{
					"id":     101,
					"vector": []float32{0.2, 0.8},
					"title":  "LISP Guide for Beginners",
					"views":  10,
				},
				{
					"id":     102,
					"vector": []float32{0.4, 0.4},
					"title":  "AI for Practitioners",
					"views":  2500,
				},
			},
			DistanceMetric: turbopuffer.DistanceMetricCosineDistance,
		},
	)
	if err != nil {
		panic(err)
	}

	// Delete posts with titles that include the word "guide"
	// and have 1000 or less views
	res, err := ns.Write(
		ctx,
		turbopuffer.NamespaceWriteParams{
			DeleteByFilter: turbopuffer.NewFilterAnd([]turbopuffer.Filter{
				turbopuffer.NewFilterIGlob("title", "*guide*"),
				turbopuffer.NewFilterLte("views", 1000),
			}),
		},
	)
	if err != nil {
		panic(err)
	}
	fmt.Println("Rows affected:", res.RowsAffected) // 1

	results, err := ns.Query(ctx, turbopuffer.NamespaceQueryParams{
		Limit: turbopuffer.LimitParam{
			Total: 1000,
		},
	})
	if err != nil {
		panic(err)
	}
	fmt.Print(turbopuffer.PrettyPrint(results.Rows)) // returns only one result
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.models.namespaces.*;
import java.util.*;

public class WriteDeleteByFilter {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("write-delete-by-filter-example-java");

    // Delete posts with titles that include the word "guide"
    // and have 1000 or less views
    var writeResult = ns.write(
      NamespaceWriteParams.builder()
        .deleteByFilter(Filter.and(Filter.iGlob("title", "*guide*"), Filter.lte("views", 1000)))
        .build()
    );
    System.out.println(writeResult.rowsAffected()); // 1

    var queryResult = ns.query(
      NamespaceQueryParams.builder().aggregateBy(Map.of("count", AggregateBy.count("id"))).build()
    );
    var aggregations = queryResult.aggregations().get();
    System.out.println(aggregations.get("count")); // 1
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region="aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'write-delete-by-filter-example-py')

ns.write(
    upsert_rows=[
        {
            "id": 101,
            "vector": [0.2, 0.8],
            "title": "LISP Guide for Beginners",
            "views": 10,
        },
        {
            "id": 102,
            "vector": [0.4, 0.4],
            "title": "AI for Practitioners",
            "views": 2500,
        },
    ],
    distance_metric="cosine_distance",
)

# Delete posts with titles that include the word "guide"
# and have 1000 or less views
result = ns.write(
    delete_by_filter=("And", [("title", "IGlob", "*guide*"), ("views", "Lte", 1000)])
)
print(result.rows_affected)  # 1

results = ns.query(order_by=("id", "asc"), limit=10)
print(len(results.rows))  # 1
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("write-delete-by-filter-example-rb")

ns.write(
  upsert_rows: [
    { id: 101, vector: [0.2, 0.8], title: "LISP Guide for Beginners", views: 10 },
    { id: 102, vector: [0.4, 0.4], title: "AI for Practitioners", views: 2500 },
  ],
  distance_metric: "cosine_distance",
)

# Delete posts with titles that include the word "guide"
# and have 1000 or less views
result = ns.write(
  delete_by_filter: [
    "And",
    [
      ["title", "IGlob", "*guide*"],
      ["views", "Lte", 1000],
    ],
  ],
)
puts result.rows_affected # 1

results = ns.query(
  order_by: [
    "id",
    "asc",
  ],
  limit: 10,
)
puts results.rows.length # 1
```
```rust
use turbopuffer::Client;
use turbopuffer::types::{DistanceMetric, Filter, RankBy, RankByAttributeOrder, Row};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("write-delete-by-filter-example-rs");

    ns.write()
        .upsert_rows([
            Row::new(101)
                .vector([0.2, 0.8])
                .insert("title", "LISP Guide for Beginners")
                .insert("views", 10),
            Row::new(102)
                .vector([0.4, 0.4])
                .insert("title", "AI for Practitioners")
                .insert("views", 2500),
        ])
        .distance_metric(DistanceMetric::CosineDistance)
        .send()
        .await?;

    // Delete posts with titles that include the word "guide"
    // and have 1000 or less views
    let result = ns
        .write()
        .delete_by_filter(Filter::and([
            Filter::iglob("title", "*guide*"),
            Filter::lte("views", 1000),
        ]))
        .send()
        .await?;
    println!("{}", result.rows_affected); // 1

    let results = ns
        .query()
        .order_by(RankBy::attribute("id", RankByAttributeOrder::Asc))
        .limit(10)
        .send()
        .await?;
    println!("{}", results.rows.len()); // 1

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const ns = tpuf.namespace(`write-delete-by-filter-example-ts`);

await ns.write({
  upsert_rows: [
    { id: 101, vector: [0.2, 0.8], title: "LISP Guide for Beginners", views: 10 },
    { id: 102, vector: [0.4, 0.4], title: "AI for Practitioners", views: 2500 },
  ],
  distance_metric: "cosine_distance",
});

// Delete posts with titles that include the word "guide"
// and have 1000 or less views
const writeResult = await ns.write({
  delete_by_filter: [
    "And",
    [
      ["title", "IGlob", "*guide*"],
      ["views", "Lte", 1000],
    ],
  ],
});
console.log(writeResult.rows_affected); // 1

const results = await ns.query({
  order_by: [
    "id",
    "asc",
  ],
  limit: 10,
});
console.log(results.rows!.length); // 1
```
<!-- /multilang -->

### Patch by filter

To patch a dynamically determined set of documents, use `patch_by_filter`. This operation will return the actual number of documents updated. When [`rows_remaining`](#responsefield-rows_remaining) is set to true in the response, there may be more documents matching your filter that can be patched, issue a follow up request to patch those documents.

This operation uses a query to determine which rows need to be patched.

If `patch_by_filter` is used in the same request as other write operations, it is applied after `delete_by_filter` but before any other write operations. `patch_by_filter` will not apply to any rows which were deleted.

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-patch-by-filter-example-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "upsert_rows": [
    {"id": 101, "vector": [0.2, 0.8], "title": "LISP Guide for Beginners", "views": 10, "status": "published"},
    {"id": 102, "vector": [0.4, 0.4], "title": "AI for Practitioners", "views": 2500, "status": "published"},
    {"id": 103, "vector": [0.6, 0.3], "title": "Rust Basics", "views": 50, "status": "published"}
  ],
  "distance_metric": "cosine_distance"
}'

# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-patch-by-filter-example-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "patch_by_filter": {
    "filters": [
      "And",
      [
        ["status", "Eq", "published"],
        ["views", "Lte", 100]
      ]
    ],
    "patch": {"status": "archived"}
  }
}'

# Response payload
# {
#   "status": "OK",
#   "message": "documents committed successfully",
#   "rows_affected": 2 // number of rows that were patched
# }
```
```cs
// dotnet add package Turbopuffer
using System;
using System.Collections.Generic;
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient
{
    // Pick the right region: https://turbopuffer.com/docs/regions
    Region = "aws-us-west-2",
};

var ns = tpuf.Namespace("write-patch-by-filter-example-csharp");

// Archive posts that are published and have 100 or fewer views
var writeResult = await ns.Write(
    new NamespaceWriteParams
    {
        PatchByFilter = new PatchByFilter
        {
            Filters = Filter.And(Filter.Eq("status", "published"), Filter.Lte("views", 100)),
            Patch = new Row().Set("status", "archived"),
        },
    }
);
Console.WriteLine(writeResult.RowsAffected); // 2

var queryResult = await ns.Query(
    new NamespaceQueryParams
    {
        OrderBy = RankBy.Attribute("id", RankByAttributeOrder.ASC),
        Limit = 10,
        IncludeAttributes = new List<string> { "status" },
    }
);
foreach (var row in queryResult.GetRows())
{
    Console.WriteLine($"ID {row.Get<long>("id")}: {row.Get<string>("status")}"); // IDs 101 and 103 are now archived
}
```
```go
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(
		option.WithRegion("aws-us-west-2"), // choose best region: https://turbopuffer.com/docs/regions
	)

	ns := tpuf.Namespace("write-patch-by-filter-example-go")

	_, err := ns.Write(
		ctx,
		turbopuffer.NamespaceWriteParams{
			UpsertRows: []turbopuffer.RowParam{
				{
					"id":     101,
					"vector": []float32{0.2, 0.8},
					"title":  "LISP Guide for Beginners",
					"views":  10,
					"status": "published",
				},
				{
					"id":     102,
					"vector": []float32{0.4, 0.4},
					"title":  "AI for Practitioners",
					"views":  2500,
					"status": "published",
				},
				{
					"id":     103,
					"vector": []float32{0.6, 0.3},
					"title":  "Rust Basics",
					"views":  50,
					"status": "published",
				},
			},
			DistanceMetric: turbopuffer.DistanceMetricCosineDistance,
		},
	)
	if err != nil {
		panic(err)
	}

	// Archive posts that are published and have 100 or fewer views
	res, err := ns.Write(
		ctx,
		turbopuffer.NamespaceWriteParams{
			PatchByFilter: turbopuffer.NamespaceWriteParamsPatchByFilter{
				Filters: turbopuffer.NewFilterAnd([]turbopuffer.Filter{
					turbopuffer.NewFilterEq("status", "published"),
					turbopuffer.NewFilterLte("views", 100),
				}),
				Patch: turbopuffer.RowParam{
					"status": "archived",
				},
			},
		},
	)
	if err != nil {
		panic(err)
	}
	fmt.Println("Rows affected:", res.RowsAffected) // 2

	results, err := ns.Query(ctx, turbopuffer.NamespaceQueryParams{
		Limit: turbopuffer.LimitParam{
			Total: 10,
		},
		IncludeAttributes: turbopuffer.IncludeAttributesParam{StringArray: []string{"status"}},
	})
	if err != nil {
		panic(err)
	}
	for _, row := range results.Rows {
		fmt.Printf("ID %v: %v\n", row["id"], row["status"]) // IDs 101 and 103 are now archived
	}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.core.*;
import com.turbopuffer.models.namespaces.*;
import java.util.*;

public class WritePatchByFilter {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("write-patch-by-filter-example-java");

    // Archive posts that are published and have 100 or fewer views
    var writeResult = ns.write(
      NamespaceWriteParams.builder()
        .patchByFilter(
          NamespaceWriteParams.PatchByFilter.builder()
            .filters(Filter.and(Filter.eq("status", "published"), Filter.lte("views", 100)))
            .patch(
              NamespaceWriteParams.PatchByFilter.Patch.builder()
                .putAdditionalProperty("status", JsonString.of("archived"))
                .build()
            )
            .build()
        )
        .build()
    );
    System.out.println(writeResult.rowsAffected()); // 2

    var queryResult = ns.query(
      NamespaceQueryParams.builder()
        .orderBy(RankBy.attribute("id", RankByAttributeOrder.ASC))
        .limit(10)
        .includeAttributes("status")
        .build()
    );
    for (var row : queryResult.rows().get()) {
      System.out.println("ID " + row.get("id") + ": " + row.get("status")); // IDs 101 and 103 are now archived
    }
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region="aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'write-patch-by-filter-example-py')

ns.write(
    upsert_rows=[
        {
            "id": 101,
            "vector": [0.2, 0.8],
            "title": "LISP Guide for Beginners",
            "views": 10,
            "status": "published",
        },
        {
            "id": 102,
            "vector": [0.4, 0.4],
            "title": "AI for Practitioners",
            "views": 2500,
            "status": "published",
        },
        {
            "id": 103,
            "vector": [0.6, 0.3],
            "title": "Rust Basics",
            "views": 50,
            "status": "published",
        },
    ],
    distance_metric="cosine_distance",
)

# Archive posts that are published and have 100 or fewer views
result = ns.write(
    patch_by_filter={
        "filters": ("And", [("status", "Eq", "published"), ("views", "Lte", 100)]),
        "patch": {"status": "archived"},
    }
)
print(result.rows_affected)  # 2

results = ns.query(order_by=("id", "asc"), include_attributes=["status"], limit=10)
for row in results.rows:
    print(f"ID {row['id']}: {row['status']}")  # IDs 101 and 103 are now archived
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("write-patch-by-filter-example-rb")

ns.write(
  upsert_rows: [
    { id: 101, vector: [0.2, 0.8], title: "LISP Guide for Beginners", views: 10, status: "published" },
    { id: 102, vector: [0.4, 0.4], title: "AI for Practitioners", views: 2500, status: "published" },
    { id: 103, vector: [0.6, 0.3], title: "Rust Basics", views: 50, status: "published" },
  ],
  distance_metric: "cosine_distance",
)

# Archive posts that are published and have 100 or fewer views
result = ns.write(
  patch_by_filter: {
    filters: [
      "And",
      [
        ["status", "Eq", "published"],
        ["views", "Lte", 100],
      ],
    ],
    patch: { status: "archived" },
  },
)
puts result.rows_affected # 2

results = ns.query(
  order_by: [
    "id",
    "asc",
  ],
  limit: 10,
  include_attributes: ["status"],
)
results.rows.each do |row|
  puts "ID #{row[:id]}: #{row[:status]}" # IDs 101 and 103 are now archived
end
```
```rust
// $ cargo add turbopuffer tokio serde --features tokio/full,serde/derive
use serde::Deserialize;
use turbopuffer::Client;
use turbopuffer::types::{
    DistanceMetric, Filter, PatchByFilter, RankBy, RankByAttributeOrder, Row,
};

#[derive(Deserialize)]
struct Post {
    id: u64,
    status: String,
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("write-patch-by-filter-example-rs");

    ns.write()
        .upsert_rows([
            Row::new(101)
                .vector([0.2, 0.8])
                .insert("title", "LISP Guide for Beginners")
                .insert("views", 10)
                .insert("status", "published"),
            Row::new(102)
                .vector([0.4, 0.4])
                .insert("title", "AI for Practitioners")
                .insert("views", 2500)
                .insert("status", "published"),
            Row::new(103)
                .vector([0.6, 0.3])
                .insert("title", "Rust Basics")
                .insert("views", 50)
                .insert("status", "published"),
        ])
        .distance_metric(DistanceMetric::CosineDistance)
        .send()
        .await?;

    // Archive posts that are published and have 100 or fewer views
    let result = ns
        .write()
        .patch_by_filter(PatchByFilter::new(
            [("status", "archived")],
            Filter::and([Filter::eq("status", "published"), Filter::lte("views", 100)]),
        ))
        .send()
        .await?;
    println!("{}", result.rows_affected); // 2

    let results = ns
        .query()
        .order_by(RankBy::attribute("id", RankByAttributeOrder::Asc))
        .include_attributes(["status"])
        .limit(10)
        .send()
        .await?;
    for row in &results.rows {
        let post: Post = row.deserialize_as()?;
        println!("ID {}: {}", post.id, post.status); // IDs 101 and 103 are now archived
    }

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const ns = tpuf.namespace(`write-patch-by-filter-example-ts`);

await ns.write({
  upsert_rows: [
    { id: 101, vector: [0.2, 0.8], title: "LISP Guide for Beginners", views: 10, status: "published" },
    { id: 102, vector: [0.4, 0.4], title: "AI for Practitioners", views: 2500, status: "published" },
    { id: 103, vector: [0.6, 0.3], title: "Rust Basics", views: 50, status: "published" },
  ],
  distance_metric: "cosine_distance",
});

// Archive posts that are published and have 100 or fewer views
const writeResult = await ns.write({
  patch_by_filter: {
    filters: [
      "And",
      [
        ["status", "Eq", "published"],
        ["views", "Lte", 100],
      ],
    ],
    patch: { status: "archived" },
  },
});
console.log(writeResult.rows_affected); // 2

const results = await ns.query({
  order_by: [
    "id",
    "asc",
  ],
  limit: 10,
  include_attributes: ["status"],
});
results.rows!.forEach((row) => {
  console.log(`ID ${row.id}: ${row.status}`); // IDs 101 and 103 are now archived
});
```
<!-- /multilang -->

### Copy from a namespace

To copy all documents from another namespace into a new, empty namespace, use
[`copy_from_namespace`](#param-copy_from_namespace). The client libraries expose a
`copy_from()` / `copyFrom()` convenience method that wraps this parameter.

Pass the optional `source_region` and `source_api_key` to copy across regions,
organizations, or cloud providers.

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-copy-from-dest-curl \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
  "copy_from_namespace": "write-copy-from-source-curl-'"$NONCE"'"
}'

# To copy across regions, organizations, or cloud providers, pass an object
# instead of a string:
# {
#   "copy_from_namespace": {
#     "source_namespace": "write-copy-from-source-curl-'"$NONCE"'",
#     "source_region": "aws-us-east-1",
#     "source_api_key": "tpuf_A1..."
#   }
# }
```
```cs
// dotnet add package Turbopuffer
using System;
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient
{
    // Pick the right region: https://turbopuffer.com/docs/regions
    Region = "aws-us-west-2",
};

var destination = tpuf.Namespace("write-copy-from-dest-csharp");
await destination.CopyFrom(
    new NamespaceCopyFromParams
    {
        SourceNamespace = "write-copy-from-source-csharp",
        // To copy across regions, organizations, or cloud providers, also set:
        // SourceRegion = "aws-us-east-1",
        // SourceApiKey = "tpuf_A1...",
    }
);
```
```go
package main

import (
	"context"
	"os"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(
		option.WithRegion("aws-us-west-2"), // choose best region: https://turbopuffer.com/docs/regions
	)

	destination := tpuf.Namespace("write-copy-from-dest-go")
	if _, err := (&destination).CopyFrom(ctx, turbopuffer.NamespaceCopyFromParams{
		SourceNamespace: "write-copy-from-source-go",
		// To copy across regions, organizations, or cloud providers, also set:
		// SourceRegion: turbopuffer.String("aws-us-east-1"),
		// SourceApiKey: turbopuffer.String("tpuf_A1..."),
	}); err != nil {
		panic(err)
	}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.models.namespaces.*;
import java.util.*;

public class WriteCopyFrom {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var destination = tpuf.namespace("write-copy-from-dest-java");
    destination.copyFrom(
      NamespaceCopyFromParams.builder()
        .sourceNamespace("write-copy-from-source-java")
        // To copy across regions, organizations, or cloud providers, also set:
        // .sourceRegion("aws-us-east-1")
        // .sourceApiKey("tpuf_A1...")
        .build()
    );
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

destination = tpuf.namespace(f'write-copy-from-dest-py')
destination.copy_from(
    source_namespace=f'write-copy-from-source-py',
    # To copy across regions, organizations, or cloud providers, also pass:
    # source_region='aws-us-east-1',
    # source_api_key='tpuf_A1...',
)
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

destination = tpuf.namespace("write-copy-from-dest-rb")
destination.copy_from(
  source_namespace: "write-copy-from-source-rb",
  # To copy across regions, organizations, or cloud providers, also pass:
  # source_region: "aws-us-east-1",
  # source_api_key: "tpuf_A1...",
)
```
```rust
use turbopuffer::Client;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let destination = client.namespace("write-copy-from-dest-rs");
    destination
        .copy_from("write-copy-from-source-rs")
        // To copy across regions, organizations, or cloud providers, also set:
        // .source_region("aws-us-east-1")
        // .source_api_key("tpuf_A1...")
        .send()
        .await?;

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const destination = tpuf.namespace(`write-copy-from-dest-ts`);
await destination.copyFrom({
  source_namespace: `write-copy-from-source-ts`,
  // To copy across regions, organizations, or cloud providers, also pass:
  // source_region: "aws-us-east-1",
  // source_api_key: "tpuf_A1...",
});
```
<!-- /multilang -->

For same-region copies, consider using the faster and cheaper
[`branch_from_namespace`](/docs/branching) operation instead.

#### Monitoring copy progress

To monitor the progress of a copy while it runs, start the copy asynchronously
and poll its status.

The client libraries expose `start_copy_from()` / `startCopyFrom()` methods that
start a copy and return a token. Pass the token to `poll_copy_from()` /
`pollCopyFrom()` to get the copy's status and, once it finishes, its result.

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/write-copy-progress-dest-curl \
  -X POST --fail-with-body --include \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Prefer: respond-async' \
  -H 'Content-Type: application/json' \
  -d '{"copy_from_namespace": "write-copy-progress-source-curl-'"$NONCE"'"}'
# Response:
#   HTTP/1.1 202 Accepted
#   Preference-Applied: respond-async
#   Location: /v1/namespaces/write-copy-progress-dest-curl/operations/tpuf-abc123
#
#   {"token": "tpuf-abc123"}

curl https://aws-us-west-2.turbopuffer.com/v1/namespaces/write-copy-progress-dest-curl/operations/tpuf-abc123 \
  -X GET --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY"
# Response (while running):
#   {
#     "status": "running",
#     "progress": "index: copied 4,294 of 12,885 MB (overall 50.2% in 72s)",
#     "progress_percent": 50.2
#   }
# Response (finished successfully):
#   {
#     "status": "finished",
#     "result": {
#       "success": {"status": "OK", "message": "namespace cloned successfully"}
#     }
#   }
# Response (operation failed):
#   {
#     "status": "finished",
#     "result": {
#       "error": {
#         "status_code": 400,
#         "detail": {"status": "error", "error": "destination namespace already exists"}
#       }
#     }
#   }
```
```cs
// dotnet add package Turbopuffer
using System;
using System.Threading.Tasks;
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient
{
    Region = "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
};

var destination = tpuf.Namespace("write-copy-progress-dest-csharp");
var copy = await destination.StartCopyFrom(
    new NamespaceStartCopyFromParams
    {
        SourceNamespace = "write-copy-progress-source-csharp",
    }
);

// Poll until the operation is finished.
while (true)
{
    var operation = await destination.PollCopyFrom(copy.Token);
    var isFinished = operation.Match(
        running: running =>
        {
            if (running.Progress is not null)
            {
                Console.WriteLine($"progress: {running.Progress}");
            }
            return false;
        },
        finished: finished =>
        {
            Console.WriteLine($"result: {finished.Result}");
            return true;
        }
    );
    if (isFinished)
    {
        break;
    }
    await Task.Delay(1000);
}
```
```go
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(
		option.WithRegion("aws-us-west-2"), // choose best region: https://turbopuffer.com/docs/regions
	)

	destination := tpuf.Namespace("write-copy-progress-dest-go")
	copy, err := destination.StartCopyFrom(ctx, turbopuffer.NamespaceStartCopyFromParams{
		SourceNamespace: "write-copy-progress-source-go",
	})
	if err != nil {
		panic(err)
	}

	for {
		operation, err := destination.PollCopyFrom(ctx, copy.Token, turbopuffer.NamespacePollCopyFromParams{})
		if err != nil {
			panic(err)
		}
		if operation.Status == "running" {
			if operation.Progress != "" {
				fmt.Println("progress:", operation.Progress)
			}
		} else {
			fmt.Println("result:", operation.Result)
			break
		}
		time.Sleep(time.Second)
	}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.models.namespaces.*;

public class WriteCopyFromProgress {

  public static void main(String[] args) throws InterruptedException {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var destination = tpuf.namespace("write-copy-progress-dest-java");
    var copy = destination.startCopyFrom(
      NamespaceStartCopyFromParams.builder()
        .sourceNamespace("write-copy-progress-source-java")
        .build()
    );

    // Poll until the operation is finished.
    while (true) {
      var operation = destination.pollCopyFrom(copy.token());
      if (operation.isRunning()) {
        var progress = operation.asRunning().progress();
        if (progress.isPresent()) {
          System.out.println("progress: " + progress.get());
        }
      } else {
        System.out.println("result: " + operation.asFinished().result());
        break;
      }
      Thread.sleep(1000);
    }
  }
}
```
```python
import time
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

destination = tpuf.namespace(f'write-copy-progress-dest-py')
copy = destination.start_copy_from(
    source_namespace=f'write-copy-progress-source-py',
)

while True:
    operation = destination.poll_copy_from(copy.token)
    if operation.status == 'running':
        if operation.progress:
            print("progress:", operation.progress)
    else:
        print("result:", operation.result)
        break
    time.sleep(1)
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

destination = tpuf.namespace("write-copy-progress-dest-rb")
copy = destination.start_copy_from(
  source_namespace: "write-copy-progress-source-rb",
)

loop do
  operation = destination.poll_copy_from(copy.token)
  if operation.status == :running
    puts "progress: #{operation.progress}" if operation.progress
  else
    puts "result: #{operation.result}"
    break
  end
  sleep 1
end
```
```rust
use std::time::Duration;

use turbopuffer::Client;
use turbopuffer::serde_json;
use turbopuffer::types::CopyFromNamespaceOperation;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let destination = client.namespace("write-copy-progress-dest-rs");
    let copy = destination
        .start_copy_from("write-copy-progress-source-rs")
        .send()
        .await?;

    // Poll until the operation is finished.
    loop {
        match destination.poll_copy_from(&copy.token).send().await? {
            CopyFromNamespaceOperation::Running(running) => {
                if let Some(progress) = running.progress {
                    println!("progress: {progress}");
                }
            }
            CopyFromNamespaceOperation::Finished(finished) => {
                println!("result: {}", serde_json::to_string(&finished.result)?);
                break;
            }
            // A status unknown to this SDK version, keep polling.
            _ => {}
        }
        tokio::time::sleep(Duration::from_secs(1)).await;
    }

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const destination = tpuf.namespace(`write-copy-progress-dest-ts`);
const copy = await destination.startCopyFrom({
  source_namespace: `write-copy-progress-source-ts`,
});

while (true) {
  const operation = await destination.pollCopyFrom(copy.token);
  if (operation.status === "running") {
    if (operation.progress) {
      console.log("progress:", operation.progress);
    }
  } else {
    console.log("result:", operation.result);
    break;
  }
  await new Promise((resolve) => setTimeout(resolve, 1000));
}
```
<!-- /multilang -->

With the HTTP API, start the copy with
`POST /v2/namespaces/:namespace/async`, which requires the `write` role. The
request body contains only `copy_from_namespace`, with the same values as the
[parameter](#param-copy_from_namespace):

```json
{
  "copy_from_namespace": "source-namespace"
}
```

The endpoint always responds with `202 Accepted`, a `Location` header that
points to the operation, and the operation's token:

```json
{
  "token": "tpuf-job-cfn-01a2b3c4-d5e6-7f80-9a1b-2c3d4e5f6a7b"
}
```

Unlike a write with the `Prefer: respond-async` header, described in
[Asynchronous requests](/docs/api-overview#asynchronous-requests), this endpoint
never runs the copy synchronously, so you always get a token back.

Poll the copy with `GET /v1/namespaces/:namespace/operations/:token`, which
requires the `read` role. The response has these fields:

- `status` (string): `running` or `finished`.
- `start_time` (string): when the copy started, such as `2026-12-14T12:52:02Z`.
- `progress` (string, optional): while the copy runs, a description of its
  progress for people to read. It can be absent. Its format can change. To
  detect that a copy finished, check `status`.
- `progress_percent` (number, optional): a best-effort estimation of the
  percentage of work completed, from 0 to 100. May not be present.
- `finish_time` (string): when the copy finished. Present once `status` is
  `finished`.
- `result` (object): present once `status` is `finished`. Contains `success`,
  with the same fields as a [write response](#response), or `error`, with the
  error's `status_code` and its [error body](/docs/errors#error-body) in
  `detail`.

turbopuffer keeps the result for one hour after the copy finishes. Polling after
that returns `404`.

## Billing

turbopuffer bills each write request for the logical bytes it writes, with a
10 KB minimum per request. Larger batches get a discount of up to 50%.
Attributes that aren't filterable cost half. Writes bill vectors at 4 bytes per
dimension, whatever their type, so `f16` and `i8` vectors cost the same to write
as `f32`. See [write billing](/pricing#faq-write-billing) for the formula.

Some operations bill differently:

- [Patches](#param-patch_rows) cost the size of the patched
  attributes, not the full documents, plus one query per write request to read
  the patched documents.
- [`delete_by_filter`](#param-delete_by_filter) costs the same as other deletes,
  plus one query per write request to find the documents to delete.
- [`patch_by_filter`](#param-patch_by_filter) costs a write and two
  queries. One query is for the filter. The other is for the patch.
- [Conditional writes](#conditional-writes) add one query per batch to check
  the condition. When the condition isn't met, turbopuffer skips the write. It
  bills no write bytes for a skipped write. It still bills the query.
- [Native embedding](/docs/embedding) bills the tokens it embeds, even when a
  conditional write then skips the row.
- [Copies](#param-copy_from_namespace) get up to a 75% write discount: a 50%
  copy discount that stacks with the batch discount. Copies from another region
  also bill the logical size copied as returned bytes.
- [Branching](#param-branch_from_namespace) costs a flat $0.032.


---

This page: [/docs/write.md](https://turbopuffer.com/docs/write.md)

All documentation pages: [/llms.txt](https://turbopuffer.com/llms.txt)

All documentation in one file: [/llms-full.txt](https://turbopuffer.com/llms-full.txt)
