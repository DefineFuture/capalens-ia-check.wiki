8. Technical trade-offs and comparison · Protocol guide and technical comparison

# MCP Resource vs Tools

*Author: Nanjing Define Future Technology Co., Ltd. (南京定义未来科技有限公司)*

> **Source.** The CapaLens guide [MCP Resource vs Tools](https://capalens.com/en/guides/mcp-resource-vs-tools/) on capalens.com, retrieved 2026-11-22. The website is current where they differ.
MCP specifications evolve. For an actual connection, check the features and protocol version supported by both your client and the server, and consult the official documentation.

To understand MCP Resources and Tools, start with two questions: What information does the application need to give the model? What capabilities does the model need to call?

Resources organize information as readable context. Tools expose operations as callable functions. They can work together, and both can return data. Treating the distinction as simply “one reads, the other writes” misclassifies read-only tools such as search, queries and calculations.

This article follows MCP version 2026-07-28, with a document review date of October 24, 2026. The business names and URIs below are illustrative examples, not claims that a particular service implements them or has passed testing. [Official specification](https://modelcontextprotocol.io/specification/2026-07-28)

## 1. Definitions: context and callable capabilities

| Dimension | Resources | Tools |
| --- | --- | --- |
| Core definition | Data or content supplied by a server to provide context for a model | Executable functions exposed by a server to retrieve information, perform calculations or carry out operations |
| Interaction design | Application-driven / application-controlled: the host application organizes, selects and includes content in context | Model-controlled: the model proposes tool calls in response to the task |
| Main question | “What information is available to consult?” | “What capability needs to be called now?” |
| Common examples | File contents, database schemas and product documentation | Search, queries, calculations, and creating or updating records |

Here, “controlled” describes the intended interaction pattern, not a mandatory interface or permission rule. An application can let users choose resources manually or add relevant content automatically. Tool calls still pass through client execution and the application's authorization mechanisms. “Model-controlled” does not mean the model can bypass the user's permissions. [Server capabilities overview](https://modelcontextprotocol.io/specification/2026-07-28/server), [MCP architecture](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)

## 2. Scenarios: decide what you are providing

The following are interface design suggestions, not protocol rules assigning each business scenario to one category.

| Scenario | A good fit for Resources | A good fit for Tools |
| --- | --- | --- |
| Coding assistant | Project README, interface documentation and source files | Searching code with filters, running checks and making changes |
| Data analysis | Table schemas, field definitions and metric definitions | Querying data by date and filters, and calculating statistics |
| Customer support assistant | Product information, return policies and frequently asked questions | Looking up a specific order, creating a ticket and starting an after-sales workflow |
| Travel assistant | Travel policies and destination information | Searching flights by departure point and date, and creating an itinerary |

For example, a travel policy makes useful, reusable context. “Find flights departing from Shanghai next Monday” is better understood as a parameterized operation. It can be a Tool even when it makes no changes to external state. The flight search example in the official learning material uses a tool interface. [Understanding MCP servers](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts)

A practical rule is to start with a Resource when the focus is accessing an identifiable content object, and a Tool when the focus is expressing an operation and its parameters. A single data source can offer both; there is no need to classify the entire service as one or the other.

## 3. Interfaces and examples: two entry points into the same system

The following fictional customer support system illustrates the interface differences. The tool calls in the table are conceptual notation, not complete JSON-RPC messages.

| Comparison | Resource example | Tool example |
| --- | --- | --- |
| Identifier | `support://policies/refund` identifies the refund policy | `search_orders` identifies an order search capability |
| Discovery | `resources/list`; parameterized resources are discovered through `resources/templates/list` | `tools/list` returns tool definitions and input schemas |
| Use | `resources/read`, with the target URI | `tools/call`, with the tool name and arguments |
| Parameterized example | Expand the template `support://orders/{order_id}` and read the resulting order resource | `search_orders({status: "pending", limit: 10})` searches orders using filters |
| Result | Text or binary resource contents | Content such as text and images; results can also include structured data or resource links |

A Resource is not necessarily a static file. Resource content can be generated dynamically from an API or database, and URI templates can express parameterized content access. Whether a server offers templates depends on its implementation. The presence of Resources alone does not establish template support. [Resources specification](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)

A Tool's result need not be separate from Resources. An order search tool could return links to order resources that the application reads as needed. The specification explicitly notes that resource links returned by tools are not guaranteed to appear in `resources/list`. An empty resource list therefore does not, by itself, establish that the service has no readable resources. [Tools specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

## 4. Three misconceptions that can affect your choice

### 1. “Tools always modify data”

Search, weather lookups and calculations can all be read-only Tools. The specification's `readOnlyHint` indicates whether a tool is expected to leave its environment unchanged. It is a server-provided behavioral hint, not runtime isolation or a security certification. In particular, declarations from an untrusted server should not be treated as verified facts. [ToolAnnotations definition](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations)

### 2. “Resource support means real-time synchronization”

Resource content update notifications and resource list change notifications are separate, optional capabilities. Check what the server declares, then verify what the client actually supports. Version 2026-07-28 uses `subscriptions/listen` to subscribe to updates for the relevant resources; do not apply an older subscription workflow directly to a newer implementation. Receiving a change notification also does not mean the application has refreshed the model's context. [Resource subscriptions and capability declarations](https://modelcontextprotocol.io/specification/2026-07-28/server/resources#subscriptions)

In that version, subscription URIs are supplied in `params.notifications.resourceSubscriptions`, and resource update notifications use `notifications/resources/updated`. `resources.subscribe` remains an optional capability declaration field, not the RPC method used here. [Subscriptions specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions)

### 3. “Resources are read-only, so they are inherently safe”

Read-only access can still expose sensitive information, permit unauthorized reads or introduce untrusted content. Resource access needs permission checks, and tool execution needs appropriate user control. MCP specifies interfaces; implementations still need authorization, data protection and clear security boundaries. The protocol cannot replace those measures. [Security and trust principles](https://modelcontextprotocol.io/specification/2026-07-28#security-and-trust-safety)

## 5. Applying the distinction: judge capabilities by evidence

The purpose of distinguishing Resources from Tools is to make a better judgment about whether an MCP service suits your application. When choosing an Intelligent Access (IA) service through CapaLens, give the specific contract, permission scope and evidence more weight than a capability label.

### What evidence to request before connecting

| Subject | Evidence to request | Limits |
| --- | --- | --- |
| Resource access | The target URI or template, negotiated protocol version, permission conditions and recorded read results | A resource listing alone does not establish successful reading, template support or correct update handling. |
| Tool calls | The tool definition, input conditions and recorded results for the calls relevant to your task | Discovery alone does not establish that every tool or argument combination succeeds. |
| Business workflow | End-to-end results for the specified client, permissions, version and use case | Success in one scenario does not guarantee other environments or long-term availability. |

Evidence should identify its date and scope. A historical result is not continuous monitoring or a guarantee of future availability. See [Connect your AI](https://capalens.com/en/#about-mcp) and [Sources and verification boundaries](https://capalens.com/en/legal/sources) for the page explanations. Documentation review and actual testing need to be distinguished for each item.

A useful test conclusion explains what was tested, under which conditions and with what result. These four evidence states should be understood separately:

| Evidence state | What it can establish | What it does not establish on its own |
| --- | --- | --- |
| Listed | An entry and its sources have been organized | A successful connection or call |
| Automated check | A specified automated check produced a recorded result in a particular environment and at a particular time | Human verification, or a guarantee that a business task can be completed |
| Human review | A person reviewed explicitly identified items and evidence | Coverage of every function, permission and scenario |
| Business workflow test | End-to-end validation was completed for a specified client, permission set, version and use case | Success in other environments, or long-term service stability |

For a Resource, checks might cover whether the target content can be read, whether permission boundaries hold, and whether the application can use updates correctly. For a Tool, checks might cover whether arguments and results meet the contract, whether failures are handled, and whether operations with side effects are properly constrained. These are dimensions for evaluating evidence; their presence in a checklist does not establish that the checks have been performed.

When reading a CapaLens entry, examine the specific test record, coverage and limitations. An item without test evidence should not be treated as verified merely because it is listed. Missing evidence should remain unknown.

Resources help applications supply appropriate context. Tools help models request appropriate operations. Reliable selection depends on a clear, reviewable basis for each claim of availability.

[Back to guides](https://capalens.com/en/guides/)
