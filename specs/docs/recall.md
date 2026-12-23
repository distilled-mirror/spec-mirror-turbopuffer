> For AI agents: Search all turbopuffer docs with https://turbopuffer.com/api/search/docs/pages?q=your+question (returns JSON with matching pages and `.md` URLs). Full page index: https://turbopuffer.com/llms.txt.

# Evaluate recall

POST /v1/namespaces/:namespace/_debug/recall

Measures search recall on a namespace.

Measure the recall of a namespace's vector index. turbopuffer picks `num` random
vectors from the namespace and runs two searches for each: an approximate nearest
neighbor (ANN) search on the index and an exhaustive search for the true nearest
neighbors. Requires an API key with the [`read`](/docs/api-overview#roles) role.

Recall is calculated as the ratio of matching vectors between the two search
results. This endpoint also returns the average number of results returned from
both the ANN index search and the exhaustive search. Ideally, these are equal.
Example of 90% recall@10:

```
             ANN                                          Exact
┌────────────────────────────┐               ┌────────────────────────────┐
│id: 9, score: 0.05          │▒              │id: 9, score: 0.05          │▒
├────────────────────────────┤▒              ├────────────────────────────┤▒
│id: 2, score: 0.12          │▒              │id: 2, score: 0.12          │▒
├────────────────────────────┤▒              ├────────────────────────────┤▒
│id: 8, score: 0.23          │▒              │id: 8, score: 0.23          │▒
├────────────────────────────┤▒              ├────────────────────────────┤▒
│id: 1, score: 0.31          │▒              │id: 1, score: 0.31          │▒
├────────────────────────────┤▒              ├────────────────────────────┤▒
│id: 3, score: 0.44          │▒              │id: 3, score: 0.44          │▒
├────────────────────────────┤▒              ├────────────────────────────┤▒
│id: 7, score: 0.52          │▒              │id: 7, score: 0.52          │▒
├────────────────────────────┤▒              ├────────────────────────────┤▒
│id: 5, score: 0.63          │▒              │id: 5, score: 0.63          │▒
├────────────────────────────┤▒              ├────────────────────────────┤▒
│id: 6, score: 0.71          │▒              │id: 6, score: 0.71          │▒
├────────────────────────────┤▒              ├────────────────────────────┤▒
│id: 11, score: 0.86         │▒              │id: 11, score: 0.86         │▒
┣─━─━─━─━─━─━─━─━─━─━─━─━─━─━┘▒   Mismatch   ┣─━─━─━─━─━─━─━─━─━─━─━─━─━─━┘▒
 id: 0, score: 0.94          ┃▒◀─────────────▶ id: 4, score: 0.88         ┃▒
┗ ━ ━ ━ ━ ━ ━ ━ ━ ━ ━ ━ ━ ━ ━ ▒              ┗ ━ ━ ━ ━ ━ ━ ━ ━ ━ ━ ━ ━ ━ ━ ▒
 ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒               ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
```

For an example of how turbopuffer uses this endpoint internally, see our [blog
post](/blog/continuous-recall).

**Note:** This endpoint can run asynchronously. See [Asynchronous requests](/docs/api-overview#asynchronous-requests).

## Request

  **num** integer
default: 25

The number of searches to run. When `rank_by` is set, omit `num` or set it
    to 1.

  ---
  **top_k** integer
default: 10

The number of nearest neighbors each search returns.

  ---
  **filters** object
optional

Filters to apply to both searches, with the same syntax as
    [query filters](/docs/filtering).

  ---
  **include_ground_truth** boolean
default: false

Whether to return each search's query vector and true nearest neighbors in
    `ground_truth`.

  ---
  **rank_by** array
optional

The [ranking function](/docs/query#param-rank_by) to evaluate recall for.
  If this field is provided `num` must be either `null` or `1`.

## Response

**avg_recall** number

The average recall across all sampled queries, expressed as a decimal between 0 and 1. A value of 1.0 indicates perfect recall (the ANN search found every result of the exhaustive search).

**avg_exhaustive_count** number

The average number of results returned by the exhaustive search across all queries. This represents the ideal number of results that should be returned.

**avg_ann_count** number

The average number of results returned by the ANN search across all queries. In most cases this should equal `avg_exhaustive_count`.

**ground_truth** array

Only present when `include_ground_truth` is `true`. One object per search:

- `query_vector` (array of numbers) is the vector the search used.
- `nearest_neighbors` (array of documents) are the true nearest neighbors from
  the exhaustive search, with their distances and vectors.

## Examples

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v1/namespaces/recall-example-curl/_debug/recall \
  -X POST --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
   "num": 5,
   "top_k": 10
 }'

# Response payload
# {
#   "avg_recall": 1.0,
#   "avg_exhaustive_count": 10.0,
#   "avg_ann_count": 10.0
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

var ns = tpuf.Namespace("recall-example-csharp");

// If an error occurs, this call raises a TurbopufferApiException if
// a retry was not successful.
var recall = await ns.Recall(new NamespaceRecallParams { Num = 5, TopK = 10 });
Console.WriteLine(recall);
// {"avg_recall": 1.0, "avg_exhaustive_count": 10.0, "avg_ann_count": 10.0}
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

	ns := tpuf.Namespace("recall-example-go")

	// If an error occurs, this call raises an error if a retry was not successful.
	recall, err := ns.Recall(ctx, turbopuffer.NamespaceRecallParams{
		Num:  turbopuffer.Int(5),
		TopK: turbopuffer.Int(10),
	})
	if err != nil {
		panic(err)
	}
	fmt.Print(turbopuffer.PrettyPrint(recall)) // returns a NamespaceRecallResult
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.models.namespaces.*;
import java.util.*;

public class Recall {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("recall-example-java");

    // If an error occurs, this call raises a TurbopufferServiceException if
    // a retry was not successful.
    var recall = ns.recall(NamespaceRecallParams.builder().num(5).topK(10).build());
    System.out.println(recall);
    // NamespaceRecallResponse{avgAnnCount=10.0, avgExhaustiveCount=10.0, avgRecall=1.0}
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'recall-example-py')

# If an error occurs, this call raises a turbopuffer.APIError if a retry was not successful.
recall = ns.recall(num=5, top_k=10)
print(recall)
# NamespaceRecallResponse(avg_ann_count=10.0, avg_exhaustive_count=10.0, avg_recall=1.0)
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("recall-example-rb")

# If an error occurs, this call raises a Turbopuffer::Errors::APIError if a retry was not successful.
recall = ns.recall(num: 5, top_k: 10)
puts recall
# {avg_ann_count: 10.0, avg_exhaustive_count: 10.0, avg_recall: 1.0}
```
```rust
use turbopuffer::Client;
use turbopuffer::serde_json;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("recall-example-rs");

    // If an error occurs, this call returns a turbopuffer::Error once retries are exhausted.
    let recall = ns.recall().num(5).top_k(10).send().await?;
    println!("{}", serde_json::to_string_pretty(&recall)?);
    // {
    //   "avg_ann_count": 10.0,
    //   "avg_exhaustive_count": 10.0,
    //   "avg_recall": 1.0
    // }

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const ns = tpuf.namespace(`recall-example-ts`);

const recall = await ns.recall({
  num: 5,
  top_k: 10,
});
console.log(recall);
```
<!-- /multilang -->

How to interpret this response:

- A recall of 1.0 means that 100% of the ideal results (from the exhaustive search) were also present in the approximate ANN results
- `avg_ann_count` equals `avg_exhaustive_count`, meaning the approximate search returned the same number of results as the exhaustive

## Billing

Billed as queries when `avg_recall` is at least 0.9 and the namespace is not empty. The number of queries is one per sample per 100K documents, with a
minimum of `num` queries. 

For example, `num=30` on a 1M document namespace is billed as 300 queries. On a smaller namespace with under 100K documents and `num=30`, it would be 30 queries.


---

This page: [/docs/recall.md](https://turbopuffer.com/docs/recall.md)

All documentation pages: [/llms.txt](https://turbopuffer.com/llms.txt)

All documentation in one file: [/llms-full.txt](https://turbopuffer.com/llms-full.txt)
