> For AI agents: Search all turbopuffer docs with https://turbopuffer.com/api/search/docs/pages?q=your+question (returns JSON with matching pages and `.md` URLs). Full page index: https://turbopuffer.com/llms.txt.

# List namespaces

GET /v1/namespaces

Lists the namespaces in your organization.

**List Namespaces** (Listing namespaces with a prefix filter.)
- List Namespaces: p50=32ms, p90=41ms, p99=66ms

Page through the namespaces in your organization, optionally filtered by prefix.
For details about one namespace, use the [metadata endpoint](/docs/metadata).
Requires an API key with the [`list`](/docs/api-overview#roles) role. The `read`
role doesn't include `list`.

## Request

**cursor** string
optional

Pass the previous response's `next_cursor` to get the next page.

---

**prefix** string
optional

Return only namespaces whose names start with the prefix. For example, `foo`
returns `foo` and `foo-bar`.

---

**page_size** integer
default: 100

The maximum number of namespaces to return per page, from 1 to 1,000.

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
curl "https://aws-us-west-2.turbopuffer.com/v1/namespaces?prefix=products-&page_size=50" \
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
    Region = "aws-us-west-2",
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
		option.WithRegion("aws-us-west-2"), // choose best region: https://turbopuffer.com/docs/regions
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
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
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
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

# List the namespaces whose names start with "products-"
namespaces = tpuf.namespaces(prefix='products-')
for namespace in namespaces:
    print('Namespace', namespace.id)
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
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
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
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
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

// List the namespaces whose names start with "products-"
for await (const namespace of tpuf.namespaces({ prefix: "products-" })) {
  console.log("Namespace", namespace.id);
}
```
<!-- /multilang -->

## Billing

turbopuffer doesn't bill requests to list namespaces.


---

This page: [/docs/namespaces.md](https://turbopuffer.com/docs/namespaces.md)

All documentation pages: [/llms.txt](https://turbopuffer.com/llms.txt)

All documentation in one file: [/llms-full.txt](https://turbopuffer.com/llms-full.txt)
