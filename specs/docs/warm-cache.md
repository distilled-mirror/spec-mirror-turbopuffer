> For AI agents: Search all turbopuffer docs with https://turbopuffer.com/api/search/docs/pages?q=your+question (returns JSON with matching pages and `.md` URLs). Full page index: https://turbopuffer.com/llms.txt.

# Warm namespace cache

GET /v1/namespaces/:namespace/hint_cache_warm

Tells turbopuffer to begin warming the namespace into cache.

**Hint Cache Warm** (Latency of the hint_cache_warm endpoint when warming is already in progress.)
- Hint Latency Only (Warming in Background): p50=1ms, p90=1ms, p99=2ms

Hint that you're about to send latency-sensitive queries to a namespace, so
turbopuffer can load it into cache and serve them with warm latency.
Requires an API key with the [`read` or `write`](/docs/api-overview#roles) role.

A common use case is for applications to send hints for all namespaces associated
with a user whenever a user begins a new session, so that users don't experience
cold latency when they trigger their first turbopuffer query.

## Request

**namespace** string
required

The name of the namespace in the request path.

## Response

turbopuffer acknowledges the hint with `202 Accepted` and doesn't wait for the
cache to warm.

**status** string

Always `ACCEPTED`.

---

**message** string

Says whether turbopuffer started warming the cache or it was already warming.

```json
{
  "status": "ACCEPTED",
  "message": "cache warm hint accepted"
}
```

## Examples

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v1/namespaces/warm-cache-example-curl/hint_cache_warm \
  -X GET --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY"

# Response payload
# { "status": "ACCEPTED", "message": "cache warm hint accepted" }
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

var ns = tpuf.Namespace("warm-cache-example-csharp");

Console.WriteLine(await ns.HintCacheWarm(new NamespaceHintCacheWarmParams()));
// {"status": "ACCEPTED", "message": "cache warm hint accepted"}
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

	ns := tpuf.Namespace("warm-cache-example-go")

	result, err := ns.HintCacheWarm(ctx, turbopuffer.NamespaceHintCacheWarmParams{})
	if err != nil {
		panic(err)
	}
	fmt.Print(turbopuffer.PrettyPrint(result))
	// {"status": "ACCEPTED", "message": "cache warm hint accepted"}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.models.namespaces.*;
import java.util.*;

public class WarmCache {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("warm-cache-example-java");

    System.out.println(ns.hintCacheWarm());
    // NamespaceHintCacheWarmResponse{status=ACCEPTED, message=cache warm hint accepted}
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'warm-cache-example-py')

print(ns.hint_cache_warm())
# NamespaceHintCacheWarmResponse(status='ACCEPTED', message='cache warm hint accepted')
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("warm-cache-example-rb")

puts ns.hint_cache_warm
# {status: :ACCEPTED, message: "cache warm hint accepted"}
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

    let ns = client.namespace("warm-cache-example-rs");

    let result = ns.hint_cache_warm().send().await?;
    println!("{}", serde_json::to_string_pretty(&result)?);
    // {
    //   "status": "ACCEPTED",
    //   "message": "cache warm hint accepted"
    // }

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const ns = tpuf.namespace(`warm-cache-example-ts`);

console.log(await ns.hintCacheWarm());
// { "status": "ACCEPTED", "message": "cache warm hint accepted" }
```
<!-- /multilang -->

## Billing

If turbopuffer is ready to serve requests with low latency, or it's already getting
the namespace ready for low-latency queries, this request is free.
Otherwise, this request is billed as a query that returns zero rows.


---

This page: [/docs/warm-cache.md](https://turbopuffer.com/docs/warm-cache.md)

All documentation pages: [/llms.txt](https://turbopuffer.com/llms.txt)

All documentation in one file: [/llms-full.txt](https://turbopuffer.com/llms-full.txt)
