<!--
   Copyright 2026 UCP Authors

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
-->

# Order Capability - MCP Binding

This document specifies the Model Context Protocol (MCP) binding for the
[Order Capability](order.md).

## Protocol Fundamentals

### Discovery

Businesses advertise MCP transport availability through their UCP profile at
`/.well-known/ucp`.

```json
{
  "ucp": {
    "version": "2026-01-11",
    "services": {
      "dev.ucp.shopping": [
        {
          "version": "2026-01-11",
          "spec": "https://ucp.dev/specification/overview",
          "transport": "mcp",
          "schema": "https://ucp.dev/services/shopping/mcp.openrpc.json",
          "endpoint": "https://business.example.com/ucp/mcp"
        }
      ]
    },
    "capabilities": {
      "dev.ucp.shopping.order": [
        {
          "version": "2026-01-11",
          "spec": "https://ucp.dev/specification/order",
          "schema": "https://ucp.dev/schemas/shopping/order.json"
        }
      ]
    }
  }
}
```

### Request Metadata

MCP clients **MUST** include a `meta` object in every request containing
protocol metadata:

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "get_order",
    "arguments": {
      "meta": {
        "ucp-agent": {
          "profile": "https://platform.example/profiles/shopping-agent.json"
        }
      },
      "order": { ... }
    }
  }
}
```

The `meta["ucp-agent"]` field is **required** on all requests to enable
[capability negotiation](overview.md#negotiation-protocol). Platforms **MAY** include
additional metadata fields.

## Tools

UCP Capabilities map 1:1 to MCP Tools.

### Identifier Pattern

MCP tools separate resource identification from payload data:

* **Requests:** For operations on existing orders (`get`), a top-level `id` parameter identifies the target
    resource. The `order` object in the request payload **MUST NOT** contain
    an `id` field.
* **Responses:** All responses include `order.id` as part of the full resource state.

| Tool                | Operation                       | Description      |
| :------------------ | :------------------------------ | :--------------- |
| `get_order`         | [Get Order](order.md#get-order) | Get an order.    |

### `get_order`

Maps to the [Get Order](order.md#get-order) operation.

#### Input Schema

* `id` (String): **Required**. The ID of the order.

#### Output Schema

* [Order](order.md#get-order) object.

#### Example

=== "Request"

    ```json
    {
      "jsonrpc": "2.0",
      "method": "get_order",
      "params": {
        "meta": {
          "ucp-agent": {
            "profile": "https://platform.example/profiles/v2026-01/shopping-agent.json"
          }
        },
        "id": "order_abc123"
      }
    }
    ```

=== "Response"

    ```json
    {
      "jsonrpc": "2.0",
      "result": {
        "ucp": {
          "version": "2026-01-11",
          "capabilities": {
            "dev.ucp.shopping.order": [
              {"version": "2026-01-11"}
            ]
          }
        },
        "id": "order_abc123",
        "checkout_id": "chk_9dc94c0f",
        "permalink_url": "https://example-merchant.com/orders/ord_a18026fb",
        "line_items": [
          {
            "id": "li_1",
            "item": {
              "id": "sku_stickers",
              "title": "UCP Demo Sticker Pack",
              "price": 599,
              "image_url": "https://example.com/images/stickers.jpg"
            },
            "quantity": {
              "total": 2,
              "fulfilled": 2
            },
            "totals": [
              {
                "type": "subtotal",
                "amount": 1198
              },
              {
                "type": "total",
                "amount": 1198
              }
            ],
            "status": "fulfilled"
          },
          {
            "id": "li_2",
            "item": {
              "id": "sku_mug",
              "title": "UCP Demo Mug",
              "price": 1999,
              "image_url": "https://example.com/images/mug.jpg"
            },
            "quantity": {
              "total": 1,
              "fulfilled": 1
            },
            "totals": [
              {
                "type": "subtotal",
                "amount": 1999
              },
              {
                "type": "total",
                "amount": 1999
              }
            ],
            "status": "fulfilled"
          }
        ],
        "fulfillment": {
          "events": [
            {
              "id": "evt_eb6dfcb4",
              "occurred_at": "2026-01-27T21:32:22.849Z",
              "type": "shipped",
              "line_items": [
                {
                  "id": "li_1",
                  "quantity": 2
                },
                {
                  "id": "li_2",
                  "quantity": 1
                }
              ],
              "tracking_number": "1Z999AA10123456784",
              "tracking_url": "https://example-carrier.com/track/1Z999AA10123456784",
              "carrier": "Mock Express",
              "description": "Package handed over to carrier."
            },
            {
              "id": "evt_60bbb7f5",
              "occurred_at": "2026-01-27T21:33:50.961Z",
              "type": "shipped",
              "line_items": [
                {
                  "id": "li_1",
                  "quantity": 2
                },
                {
                  "id": "li_2",
                  "quantity": 1
                }
              ],
              "tracking_number": "1Z999AA10123456784",
              "tracking_url": "https://example-carrier.com/track/1Z999AA10123456784",
              "carrier": "Mock Express",
              "description": "Package handed over to carrier."
            },
            {
              "id": "evt_ecc976fa",
              "occurred_at": "2026-01-27T21:33:51.595Z",
              "type": "shipped",
              "line_items": [
                {
                  "id": "li_1",
                  "quantity": 2
                },
                {
                  "id": "li_2",
                  "quantity": 1
                }
              ],
              "tracking_number": "1Z999AA10123456784",
              "tracking_url": "https://example-carrier.com/track/1Z999AA10123456784",
              "carrier": "Mock Express",
              "description": "Package handed over to carrier."
            },
            {
              "id": "evt_379b8331",
              "occurred_at": "2026-01-27T21:33:57.254Z",
              "type": "shipped",
              "line_items": [
                {
                  "id": "li_1",
                  "quantity": 2
                },
                {
                  "id": "li_2",
                  "quantity": 1
                }
              ],
              "tracking_number": "1Z999AA10123456784",
              "tracking_url": "https://example-carrier.com/track/1Z999AA10123456784",
              "carrier": "Mock Express",
              "description": "Package handed over to carrier."
            },
            {
              "id": "evt_073ec7d4",
              "occurred_at": "2026-01-27T21:33:58.237Z",
              "type": "shipped",
              "line_items": [
                {
                  "id": "li_1",
                  "quantity": 2
                },
                {
                  "id": "li_2",
                  "quantity": 1
                }
              ],
              "tracking_number": "1Z999AA10123456784",
              "tracking_url": "https://example-carrier.com/track/1Z999AA10123456784",
              "carrier": "Mock Express",
              "description": "Package handed over to carrier."
            }
          ]
        },
        "adjustments": [],
        "totals": [
          {
            "type": "subtotal",
            "amount": 3197
          },
          {
            "type": "total",
            "amount": 3197
          }
        ],
        "event_id": "evt_073ec7d4",
        "created_time": "2026-01-27T21:33:58.237Z"
      }
    }
    ```

## Error Handling

Error responses follow JSON-RPC 2.0 format while using the UCP error structure
defined in the [Core Specification](overview.md). The UCP error object is
embedded in the JSON-RPC error's `data` field:

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -36538,
    "message": "Unauthorized",
    "data": {
      "status": "error",
      "errors": [
        {
          "code": "require_identity_linking",
          "message": "Additional authorization required",
          "severity": "requires_authorization",
        }
      ]
    }
  }
}
```

## Conformance

A conforming MCP transport implementation **MUST**:

1. Implement JSON-RPC 2.0 protocol correctly.
2. Provide all core order tools defined in this specification.
3. Handle errors with UCP-specific error codes embedded in the JSON-RPC error
    object.
4. Validate tool inputs against UCP schemas.
5. Support HTTP transport with streaming.

## Implementation

UCP operations are defined using [OpenRPC](https://open-rpc.org/) (JSON-RPC
schema format). The [MCP specification](https://modelcontextprotocol.io/)
requires all tool invocations to use a `tools/call` method with the operation
name and arguments wrapped in `params`. Implementers **MUST** apply this
transformation:

| OpenRPC  | MCP                |
|:---------|:-------------------|
| `method` | `params.name`      |
| `params` | `params.arguments` |

**Param conventions:**

* `meta` contains request metadata
* `id` identifies the target resource (path parameter equivalent)
* `order` contains the domain payload (body equivalent)

**Example:** Given the `get_order` operation defined in OpenRPC:

```json
{
  "method": "get_order",
  "params": {
    "meta": {
      "ucp-agent": { "profile": "https://..." }
    },
    "id": "order_abc123"
  }
}
```

Implementers **MUST** expose this as an MCP `tools/call` endpoint:

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "get_order",
    "arguments": {
      "meta": {
        "ucp-agent": { "profile": "https://..." }
      },
      "id": "order_abc123"
    }
  }
}
```
