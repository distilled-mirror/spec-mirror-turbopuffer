> For AI agents: Search all turbopuffer docs with https://turbopuffer.com/api/search/docs/pages?q=your+question (returns JSON with matching pages and `.md` URLs). Full page index: https://turbopuffer.com/llms.txt.

# API overview

The turbopuffer REST API lets you interact with the turbopuffer platform programmatically. Use it to perform operations like writing data, querying, managing namespaces, and more.

## Authentication

All API calls require authenticating with a turbopuffer API key. You can create and expire API keys in the [dashboard](/dashboard).

The HTTP API expects the API key to be formatted as a standard Bearer token and passed in the Authorization header, like this:

```http
Authorization: Bearer <API_KEY>
```

### Roles

Each API key has one or more roles, which you select when you create the key in the dashboard. A request with a key that lacks the endpoint's role returns `403 Forbidden`.

| Role    | Endpoints                                                                                                                                  |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `admin` | Can call every endpoint.                                                                                                                   |
| `write` | [Write](/docs/write), [delete namespace](/docs/delete-namespace), [update namespace metadata](/docs/update-metadata), [warm cache](/docs/warm-cache). |
| `read`  | [Query](/docs/query), [explain query](/docs/explain-query), [get namespace metadata](/docs/metadata), [recall](/docs/recall), [warm cache](/docs/warm-cache), polling an [asynchronous request](#asynchronous-requests). |
| `list`  | [List namespaces](/docs/namespaces).                                                                                                        |

**Note:** Roles don't include each other, except `admin`. The `read` role doesn't include `list`. A key with only the `write` role can't query. Give a service that writes and queries both `write` and `read`.

## Encoding

The API uses JSON encoding for both request and response payloads.

## Compression

The API supports standard HTTP compression headers. However, for most workloads, turning off compression offers the best performance. turbopuffer clients are typically CPU constrained, not network bandwidth constrained.

The official client libraries turn off request and response compression by default.

## Error responses

If an error occurs for your request, all endpoints return a JSON payload in the following format:

```json
{
  "status": "error",
  "error": "an error message"
}
```

See [Error responses](/docs/errors) for each status code, its cause, and how to
fix or retry it.

## Asynchronous requests

Some long-running operations can run asynchronously rather than holding the connection open until they finish. The official turbopuffer client libraries handle this automatically and transparently: the call blocks until the operation finishes.

Make sure to [configure the request timeout](#configuring-timeouts) long enough for the operation to complete. In case of a timeout, the operation still continues server-side. The rest of this section is only relevant if you call the HTTP API directly.

Operations that support asynchronous requests are:

- [copy_from_namespace](/docs/write#param-copy_from_namespace)
- [recall evaluation](/docs/recall)

### Turn on asynchronous requests

To turn on asynchronous requests, send the `Prefer: respond-async` header to allow the server to start the operation in the background. The server then returns `202 Accepted` with a `Location` header pointing to the operation.

Poll the URL in the `Location` header with `GET` until `status` is `finished`. The response then includes the `result`. turbopuffer keeps the result for one hour after the operation finishes. Polling afterwards returns `404`.

**Note:** The `Prefer: respond-async` header defines a preference. turbopuffer might still return a synchronous response for efficiency or load reasons.

While `status` is `running`, the response can include two optional progress fields:

- `progress`: a human-readable description of the work in progress. Its format can change.
- `progress_percent`: a best-effort estimation of the percentage of work completed, from 0 to 100. Only some operations report this.

### Configuring timeouts

<!-- multilang -->
```bash
curl https://aws-us-west-2.turbopuffer.com/v2/namespaces/asyncreq-dst-curl \
  -X POST --fail-with-body --include \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY" \
  -H 'Prefer: respond-async' \
  -H 'Content-Type: application/json' \
  -d '{"copy_from_namespace": "asyncreq-src-curl-'"$NONCE"'"}'
# Response:
#   HTTP/1.1 202 Accepted
#   Preference-Applied: respond-async
#   Location: /v1/namespaces/asyncreq-dst-curl/operations/tpuf-abc123
#
#   {"token": "tpuf-abc123"}

curl https://aws-us-west-2.turbopuffer.com/v1/namespaces/asyncreq-dst-curl/operations/tpuf-abc123 \
  -X GET --fail-with-body \
  -H "Authorization: Bearer $TURBOPUFFER_API_KEY"
# Response (while running):
#   {"status": "running"}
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
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient{ Region = "aws-us-west-2" };

var ns = tpuf.Namespace("asyncreq-dst-csharp");

// Allow up to 30 minutes for the call to complete.
await ns
    .WithOptions(options => options with { Timeout = TimeSpan.FromMinutes(30) })
    .CopyFrom(
        new NamespaceCopyFromParams
        {
            SourceNamespace = "asyncreq-src-csharp",
        }
    );
```
```go
package main

import (
	"context"
	"os"
	"time"

	"github.com/turbopuffer/turbopuffer-go/v2"
	"github.com/turbopuffer/turbopuffer-go/v2/option"
)

func main() {
	ctx := context.Background()
	tpuf := turbopuffer.NewClient(option.WithRegion("aws-us-west-2"))
	ns := tpuf.Namespace("asyncreq-dst-go")

	// Allow up to 30 minutes for the call to complete.
	copyCtx, cancel := context.WithTimeout(ctx, 30*time.Minute)
	defer cancel()
	_, err := (&ns).CopyFrom(
		copyCtx,
		turbopuffer.NamespaceCopyFromParams{
			SourceNamespace: "asyncreq-src-go",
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
import java.time.Duration;
import java.util.*;

public class AsyncRequest {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder().fromEnv().region("aws-us-west-2").build();
    var ns = tpuf.namespace("asyncreq-dst-java");

    // Allow up to 30 minutes for the call to complete.
    ns.copyFrom(
      NamespaceCopyFromParams.builder()
        .sourceNamespace("asyncreq-src-java")
        .build(),
      RequestOptions.builder().timeout(Duration.ofMinutes(30)).build()
    );
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(region='aws-us-west-2')
ns = tpuf.namespace(f'asyncreq-dst-py')

# Allow up to 30 minutes for the call to complete.
ns.copy_from(
    source_namespace=f'asyncreq-src-py',
    timeout=30 * 60,
)
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(region: "aws-us-west-2")
ns = tpuf.namespace("asyncreq-dst-rb")

# Allow up to 30 minutes for the call to complete.
ns.copy_from(
  source_namespace: "asyncreq-src-rb",
  request_options: { timeout: 30 * 60 },
)
```
```rust
use std::time::Duration;

use turbopuffer::Client;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("asyncreq-dst-rs");

    // Allow up to 30 minutes for the call to complete.
    ns.copy_from("asyncreq-src-rs")
        .timeout(Duration::from_secs(30 * 60))
        .send()
        .await?;

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({region: "aws-us-west-2"});
const ns = tpuf.namespace(`asyncreq-dst-ts`);

// Allow up to 30 minutes for the call to complete.
await ns.copyFrom(
    { source_namespace: `asyncreq-src-ts` },
    { timeout: 30 * 60 * 1000 },
);
```
<!-- /multilang -->

## Specification

The API has a public OpenAPI specification available at:

https://github.com/turbopuffer/turbopuffer-openapi


---

This page: [/docs/api-overview.md](https://turbopuffer.com/docs/api-overview.md)

All documentation pages: [/llms.txt](https://turbopuffer.com/llms.txt)

All documentation in one file: [/llms-full.txt](https://turbopuffer.com/llms-full.txt)
