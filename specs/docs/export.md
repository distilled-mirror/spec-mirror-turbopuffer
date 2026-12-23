> For AI agents: Search all turbopuffer docs with https://turbopuffer.com/api/search/docs/pages?q=your+question (returns JSON with matching pages and `.md` URLs). Full page index: https://turbopuffer.com/llms.txt.

# Export documents

To get every document out of a namespace, page through [query](/docs/query)
results in ID order. If you only need the documents in another namespace,
[branch](/docs/branching) or [copy](/docs/write#param-copy_from_namespace) it
instead: copying or branching is faster and costs less than an export plus a re-upsert.

## Copy or branch when you don't change the documents

Export only when the documents have to pass through your code: to transform
them, to make schema changes that turbopuffer can't apply in place, or to take them
out of turbopuffer. For everything else, use one of these:

| To                                               | Use                                                                                                                         |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Duplicate a namespace in the same region         | [`branch_from_namespace`](/docs/branching): instant for any size, $0.032 per branch.                                        |
| Copy to another region, cloud, or organization   | [`copy_from_namespace`](/docs/write#param-copy_from_namespace) with `source_region` or `source_api_key`.                    |
| Copy only some documents                         | `copy_from_namespace`, then [`delete_by_filter`](/docs/write#param-delete_by_filter) on the copy.                           |
| Re-encrypt with a new key, or change shard count | `copy_from_namespace` with a new [`encryption`](/docs/write#param-encryption) or [`sharding`](/docs/write#param-sharding). |
| Keep an isolated backup                          | `copy_from_namespace`. See [Cross-region backups](/docs/backups).                                                           |

**Note:** turbopuffer bills copies at up to a 75% write discount.

## Page through results by ID

Query with `order_by` set to `["id", "asc"]`. Filter on IDs greater than the
last ID of the previous page. Request up to 10,000 documents per page, which
is the maximum `limit`. Stop when a page returns fewer.

Set `include_attributes` to `true`. By default, queries return only `id`, so an
export without it returns only IDs.

<!-- multilang -->
```cs
// dotnet add package Turbopuffer
using System;
using System.Text.Json;
using Turbopuffer;
using Turbopuffer.Models.Namespaces;

using var tpuf = new TurbopufferClient
{
    // Pick the right region: https://turbopuffer.com/docs/regions
    Region = "aws-us-west-2",
};

var ns = tpuf.Namespace("export-example-csharp");

JsonElement? lastId = null;
while (true)
{
    var queryParams = new NamespaceQueryParams
    {
        OrderBy = RankBy.Attribute("id", RankByAttributeOrder.ASC),
        Limit = 10_000,
        IncludeAttributes = true,
    };
    if (lastId != null)
    {
        queryParams = queryParams with { Filters = Filter.Gt("id", lastId) };
    }
    var result = await ns.Query(queryParams);
    var rows = result.GetRows();

    // Do something with the page of results.
    foreach (var row in rows)
    {
        Console.WriteLine(row);
    }

    if (rows.Count < 10_000)
    {
        break;
    }
    lastId = rows[^1]["id"];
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

	ns := tpuf.Namespace("export-example-go")

	var lastID any
	for {
		var filters turbopuffer.Filter
		if lastID != nil {
			filters = turbopuffer.NewFilterGt("id", lastID)
		}

		result, err := ns.Query(
			ctx,
			turbopuffer.NamespaceQueryParams{
				OrderBy: turbopuffer.NewRankByAttribute("id", turbopuffer.RankByAttributeOrderAsc),
				Limit: turbopuffer.LimitParam{
					Total: 10_000,
				},
				Filters:           filters,
				IncludeAttributes: turbopuffer.IncludeAttributesParam{Bool: turbopuffer.Bool(true)},
			},
		)
		if err != nil {
			panic(err)
		}

		// Do something with the page of results.
		fmt.Print(turbopuffer.PrettyPrint(result.Rows))

		if len(result.Rows) < 10_000 {
			break
		}
		lastID = result.Rows[len(result.Rows)-1]["id"]
	}
}
```
```java
package com.turbopuffer.docs;

import com.turbopuffer.client.okhttp.*;
import com.turbopuffer.core.*;
import com.turbopuffer.models.namespaces.*;

public class Export {

  public static void main(String[] args) {
    var tpuf = TurbopufferOkHttpClient.builder()
      .fromEnv()
      .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
      .build();

    var ns = tpuf.namespace("export-example-java");

    JsonValue lastId = null;
    while (true) {
      var queryParams = NamespaceQueryParams.builder()
        .orderBy(RankBy.attribute("id", RankByAttributeOrder.ASC))
        .limit(10_000)
        .includeAttributes(true);
      if (lastId != null) {
        queryParams = queryParams.filters(Filter.gt("id", lastId));
      }
      var result = ns.query(queryParams.build());
      var rows = result.rows().get();

      // Do something with the page of results.
      System.out.println(rows);

      if (rows.size() < 10_000) {
        break;
      }
      lastId = rows.get(rows.size() - 1).get("id");
    }
  }
}
```
```python
import turbopuffer

tpuf = turbopuffer.Turbopuffer(
    region='aws-us-west-2', # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace(f'export-example-py')

last_id = None
while True:
    result = ns.query(
        order_by=('id', 'asc'),
        limit=10_000,
        include_attributes=True,
        filters=('id', 'Gt', last_id) if last_id is not None else turbopuffer.omit,
    )

    # Do something with the page of results.
    print(result)

    if len(result.rows) < 10_000:
        break
    last_id = result.rows[-1].id
```
```ruby
require "turbopuffer"

tpuf = Turbopuffer::Client.new(
  region: "aws-us-west-2", # choose best region: https://turbopuffer.com/docs/regions
)

ns = tpuf.namespace("export-example-rb")

last_id = nil
loop do
  filters = last_id ? ["id", "Gt", last_id] : nil
  result = ns.query(
    order_by: ["id", "asc"],
    limit: 10_000,
    include_attributes: true,
    filters: filters,
  )

  # Do something with the page of results.
  puts result.rows

  break if result.rows.length < 10_000
  last_id = result.rows.last.id
end
```
```rust
use turbopuffer::Client;
use turbopuffer::serde_json;
use turbopuffer::types::{Filter, RankBy, RankByAttributeOrder};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // The API key is read from TURBOPUFFER_API_KEY. Create one here: https://turbopuffer.com/dashboard
    let client = Client::builder()
        .region("aws-us-west-2") // choose best region: https://turbopuffer.com/docs/regions
        .build()?;

    let ns = client.namespace("export-example-rs");

    let mut last_id = None;
    loop {
        let mut query = ns
            .query()
            .order_by(RankBy::attribute("id", RankByAttributeOrder::Asc))
            .limit(10_000)
            .include_attributes(true);
        if let Some(last_id) = last_id {
            query = query.filters(Filter::gt("id", last_id));
        }
        let result = query.send().await?;

        // Do something with the page of results.
        println!("{}", serde_json::to_string_pretty(&result.rows)?);

        if result.rows.len() < 10_000 {
            break;
        }
        last_id = result.rows.last().map(|row| row.id.clone());
    }

    Ok(())
}
```
```typescript
import { Turbopuffer } from "@turbopuffer/turbopuffer";

const tpuf = new Turbopuffer({
  region: "aws-us-west-2", // choose best region: https://turbopuffer.com/docs/regions
});

const ns = tpuf.namespace(`export-example-ts`);

let lastId: string | number | null = null;
while (true) {
  const result = await ns.query({
    order_by: ["id", "asc"],
    limit: 10_000,
    include_attributes: true,
    filters: lastId !== null ? ["id", "Gt", lastId] : undefined,
  });

  // Do something with the page of results.
  console.log(result.rows);

  if (result.rows!.length < 10_000) break;
  lastId = result.rows![result.rows!.length - 1].id;
}
```
<!-- /multilang -->

Running an export requires an API key with the
[`read`](/docs/api-overview#roles) role.
turbopuffer bills each page as a query.

## Export a branch for a consistent snapshot

An export reads the namespace while it changes, one page at a time. Writes
during the export affect it depending on where they happen:

- A new document appears only if its ID sorts after the last page you read.
- A deleted document disappears only if you haven't exported it yet.
- The export misses changes to documents you already exported.

To export a single point in time, [branch](/docs/branching) the namespace
first, export the branch, then delete it. Branching is instant. The branch
only includes writes committed before you create it.

## Upsert into a new namespace to change the schema

You can't change an attribute's type, change most index settings, or delete an
attribute in place, as [Schema](/docs/schema) explains. To make those changes, export
the documents, transform them, and upsert them into a new namespace that sets
the new schema on its first write.

Write in large batches to keep the re-upsert fast and cheap. See
[Ingestion](/docs/ingestion).

## Next steps

- [Branching](/docs/branching): copy-on-write clones and when to copy instead.
- [Cross-region backups](/docs/backups): copy namespaces to another region on a
  schedule.
- [Ingestion](/docs/ingestion): write exported documents back quickly.


---

This page: [/docs/export.md](https://turbopuffer.com/docs/export.md)

All documentation pages: [/llms.txt](https://turbopuffer.com/llms.txt)

All documentation in one file: [/llms-full.txt](https://turbopuffer.com/llms-full.txt)
