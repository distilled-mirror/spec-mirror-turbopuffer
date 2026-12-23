> For AI agents: Search all turbopuffer docs with https://turbopuffer.com/api/search/docs/pages?q=your+question (returns JSON with matching pages and `.md` URLs). Full page index: https://turbopuffer.com/llms.txt.

# Delete namespace

DELETE /v2/namespaces/:namespace

Deletes a namespace and all its documents.

Delete a namespace and all its documents. Requires an API key with the [`write`](/docs/api-overview#roles) role.

After the request returns `200 OK`, you can reuse the namespace name by writing to it again.

**Warning:** Deleting a namespace is irreversible. All documents in the namespace will be permanently deleted.

## Request

**namespace** string
required

The name of the namespace in the request path.

## Response

**status** string

Always `OK`.

```json
{
  "status": "OK"
}
```

If the namespace doesn't exist, turbopuffer returns `404 Not Found` with the message `namespace '<name>' was not found`.

## Examples

<!-- multilang -->
```bash
# choose best region: https://turbopuffer.com/docs/regions
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/delete-namespace-example-curl \
  -X DELETE --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY"

# Response payload
# {
#   "status": "ok"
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

var ns = tpuf.Namespace("delete-namespace-example-csharp");

// If an error occurs, this call raises a TurbopufferApiException if
// a retry was not successful.
await ns.DeleteAll(new NamespaceDeleteAllParams());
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

	ns := tpuf.Namespace("delete-namespace-example-go")

	_, err = ns.DeleteAll(ctx, turbopuffer.NamespaceDeleteAllParams{})
	if err != nil {
		// Returns an error if the deletion is not successful even after
		// retries.
		panic(err)
	}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;

public class DeleteNamespace {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("delete-namespace-example-java");

    // If an error occurs, this call raises a TurbopufferServiceException if
    // a retry was not successful.
    ns.deleteAll();
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'delete-namespace-example-py')
# If an error occurs, this call raises a turbopuffer.APIError if a retry was not successful.
ns.delete_all()
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("delete-namespace-example-rb")
# If an error occurs, this call raises a Turbopuffer::Errors::APIError if a retry was not successful.
ns.delete_all
```
```rust
use turbopuffer::Client;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("delete-namespace-example-rs");
    // If an error occurs, this call returns a turbopuffer::Error once retries are exhausted.
    ns.delete_all().send().await?;

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const ns = tpuf.namespace(`delete-namespace-example-ts`);

await ns.deleteAll();
```
<!-- /multilang -->

## Billing

turbopuffer doesn't bill the delete request. Storage billing for the namespace
stops when you delete it.


---

This page: [/docs/delete-namespace.md](https://turbopuffer.com/docs/delete-namespace.md)

All documentation pages: [/llms.txt](https://turbopuffer.com/llms.txt)

All documentation in one file: [/llms-full.txt](https://turbopuffer.com/llms-full.txt)
