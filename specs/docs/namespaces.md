# List namespaces

GET /v1/namespaces

Lists the namespaces in your organization.

**List Namespaces** (Listing namespaces with a prefix filter.)
- List Namespaces: p50=32ms, p90=41ms, p99=66ms

Paginate through your namespaces. Paginate through the list of namespaces, optionally with a given prefix. You can retrieve more information about a specific namespace with the [metadata endpoint](/docs/metadata).

This endpoint is available to API keys with list or admin permissions.

## Request

**cursor** string
optional

retrieve the next page of results (pass `next_cursor` from the response payload)

---

**prefix** string
optional

retrieve only namespaces that match the prefix, e.g. `foo` would return `foo` and `foo-bar`.

---

**page_size** string
default: 100

limit the number of results per page (max of 1000)

## Response

**namespaces** array

An array of namespace objects. Each namespace object contains:

* `id` (string): the namespace identifier

Example:
```json
[
  {
    "id": "my-namespace"
  },
  {
    "id": "test-namespace"
  },
  {
    "id": "production-data"
  }
]
```

**next_cursor** string

A cursor for pagination. Pass this value as the `cursor` parameter in the next request to retrieve the next page of results. Only present when there are more namespaces to retrieve.

## Examples

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
# List the namespaces whose names start with "products-"
curl "https://gcp-us-central1.turbopuffer.com/v1/namespaces?prefix=products-&page_size=50" \
  --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY"

# Response payload
# {
#   "namespaces": [
#     {
#       "id": "products-en",
#     },
#     {
#       "id": "products-fr",
#     },
#   ]
#   "next_cursor": "cHJvZHVjdHMtZnI="
# }
#
# Unlike with the SDKs, you'll need to paginate through the results manually
# using `next_cursor`.
```
```cs
// dotnet add package Turbopuffer
using System;
using Turbopuffer;
using Turbopuffer.Models;

using var tpuf = new TurbopufferClient
{
    // Pick the right region: https://turbopuffer.com/docs/regions
    Region = "gcp-us-central1",
};

// List the namespaces whose names start with "products-"
var namespaces = await tpuf.Namespaces(
    new ClientNamespacesParams { Prefix = "products-" }
);
await foreach (var ns in namespaces.Paginate())
{
    Console.WriteLine($"Namespace: {ns.ID}");
}
```
```go
package main

import (
	"context"
	"fmt"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(
		option.WithRegion("gcp-us-central1"), // choose best region: https://turbopuffer.com/docs/regions
	)

	// List the namespaces whose names start with "products-"
	namespaces := tpuf.NamespacesAutoPaging(ctx, turbopuffer.NamespacesParams{
		Prefix: turbopuffer.String("products-"),
	})
	for namespaces.Next() {
		fmt.Println("Namespace:", namespaces.Current().ID)
	}
	if err := namespaces.Err(); err != nil {
		panic(err.Error())
	}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.models.*;

public class Namespaces {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("gcp-us-central1") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    // List the namespaces whose names start with "products-"
    var namespaces = tpuf.namespaces(ClientNamespacesParams.builder().prefix("products-").build());
    for (var namespace : namespaces.autoPager()) {
      System.out.println("Namespace: " + namespace.id());
    }
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='gcp-us-central1', # choose best region: https://turbopuffer.com/docs/regions
)

# List the namespaces whose names start with "products-"
namespaces = tpuf.namespaces(prefix='products-')
for namespace in namespaces:
    print('Namespace', namespace.id)
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "gcp-us-central1", # choose best region: https://turbopuffer.com/docs/regions
)

# List the namespaces whose names start with "products-"
tpuf.namespaces(prefix: "products-").auto_paging_each do |namespace|
  puts "Namespace #{namespace.id}"
end
```
```rust
// $ cargo add turbopuffer tokio futures --features tokio/full
use futures::TryStreamExt;
use turbopuffer::Client;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("gcp-us-central1") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    // List the namespaces whose names start with "products-"
    let mut namespaces = client.namespaces().prefix("products-").into_stream();
    while let Some(namespace) = namespaces.try_next().await? {
        println!("Namespace {}", namespace.id);
    }

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "gcp-us-central1", // choose best region: https://turbopuffer.com/docs/regions
});

// List the namespaces whose names start with "products-"
for await (const namespace of tpuf.namespaces({ prefix: "products-" })) {
  console.log("Namespace", namespace.id);
}
```
<!-- /multilang -->


---

This page: [/docs/namespaces.md](https://turbopuffer.com/docs/namespaces.md)

All documentation pages: [/llms.txt](https://turbopuffer.com/llms.txt)

All documentation in one file: [/llms-full.txt](https://turbopuffer.com/llms-full.txt)
