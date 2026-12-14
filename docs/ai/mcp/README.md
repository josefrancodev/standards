# MCP

A protocol that connects AI applications to other systems, so that a model can look things up and take actions in them. The name stands for Model Context Protocol.

- **Documentation:** [MCP specification](https://modelcontextprotocol.io/specification/latest), with an [introduction](https://modelcontextprotocol.io/)
- **Publisher:** [Agentic AI Foundation](https://aaif.io/projects), part of the Linux Foundation. Anthropic created the protocol
- **Version:** 2026-07-28. Versions are named after their date
- **License:** [Apache 2.0 and MIT](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/LICENSE). The project is moving from MIT to Apache 2.0, which includes a patent licence from its contributors. Older contributions can still be under MIT

## Purpose

A model on its own can't see your files, your calendar or your company's database. Without a standard, every AI application needs its own connection to each of those systems. With MCP, a system gets one server, and any application that speaks the protocol can use it.

## When to use it

Use it to make a system available to AI applications that you don't control, or to let your own application use servers that others have written.

If your program always makes the same call to the same service, call its API directly. MCP is useful when a model has to find out what is possible and choose. To hand a whole job to another agent, which plans its own work, look at [A2A](../a2a/README.md).

A server can give a model instructions and act on your behalf, so connect only to servers that you trust. The specification says that people should be able to refuse any action.

## Context

Chat assistants and coding tools use MCP to reach other systems. The project keeps a [list of them](https://modelcontextprotocol.io/clients).

Messages follow [JSON-RPC 2.0](https://www.jsonrpc.org/specification), a small format for calling functions on another computer. They travel over [HTTP](../../web/http/README.md), or directly between two programs on the same machine. Access to remote servers is based on a draft of OAuth 2.1, the planned successor to [OAuth 2.0](../../identity/oauth-2/README.md). An [agent skill](../agent-skills/README.md) can explain to a model when and how to use a server's tools.

The 2026-07-28 version changed how a conversation works, so many older guides no longer match it. See [No session to keep](#no-session-to-keep).

## Data model

An AI application talks to servers, and each server offers things that the application can use. There are three kinds, and the difference is mainly who decides to use them: the model, the application or the user.

```mermaid
classDiagram
  class Host {
    the AI application
  }
  class Client {
    protocolVersion
    clientInfo
    clientCapabilities
  }
  class Server {
    supportedVersions
    capabilities
    instructions
  }
  class Tool {
    name
    description
    inputSchema
    outputSchema
    annotations
  }
  class Resource {
    uri
    name
    mimeType
  }
  class Prompt {
    name
    description
    arguments
  }
  class CallToolResult {
    content
    structuredContent
    isError
  }

  Host "1" --> "*" Client : creates
  Client "*" --> "1" Server : sends requests to
  Server "1" --> "*" Tool : offers
  Server "1" --> "*" Resource : offers
  Server "1" --> "*" Prompt : offers
  Tool --> CallToolResult : returns
```

The names are the standard's own, except for the line in `Host`. The relation labels are descriptions.

### Hosts, clients and servers

The host is the application that a person uses, such as a chat assistant or a code editor. It runs the model and decides what the model may do. For each server, it creates a client, which is the part of the application that talks to that one server.

A server stands in front of a system, such as a library catalogue or a folder of files. It can be a small program on your own computer or a service on the internet. It sees only what the client sends it. It can't read the rest of the conversation, or see the other servers.

`capabilities` says which features a server supports, and `clientCapabilities` does the same for the client. Neither side may use a feature that the other hasn't declared.

### Tools

A tool is something that the model can do, such as searching a catalogue or reserving a book. The model reads the `name` and `description` of each tool and decides for itself when to call one, so the description matters as much as the code.

`inputSchema` says which values a call needs. It is written in [JSON Schema](../../meta/json-schema/README.md), and so is the optional `outputSchema` for the answer. `annotations` can hint that a tool only reads, or that it may destroy something. They are the server's own claims, so an application shouldn't trust them unless it trusts the server.

The answer has `content`, such as text or images for the model to read. It can also have `structuredContent`, which is data for a program to use.

### Resources and prompts

A resource is something to read, such as a file or a database record. Each one has a `uri` as its address. The application chooses which ones to show to the model, for example when a person attaches a document. A server can also offer templates for addresses, where the application fills in a part.

A prompt is a prepared message that a person picks, often from a menu or by typing a command. Its `arguments` are blanks to fill in. A library might offer a prompt called "Recommend a book", with the reader's age as an argument.

### Asking the person

Sometimes a server needs something that only the person knows. It can then answer a request with a question, which the standard calls elicitation. The application shows the question, and the person can accept, decline or close it.

There are two modes. In `form` mode, the application shows a short form and passes on the answers. Servers must not use this for passwords or payment details. Those need `url` mode, which sends the person to a web page, so that the application never sees what is typed there.

### Example

This is a tool of a library's server, as it appears in the answer to `tools/list`:

```json
{
  "name": "reserve_book",
  "description": "Reserve a library book for the signed-in reader.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "bookId": {
        "type": "string",
        "description": "The book's number in the catalogue"
      }
    },
    "required": ["bookId"]
  },
  "annotations": {
    "readOnlyHint": false,
    "destructiveHint": false
  }
}
```

The description tells the model when the tool is useful, and the schema tells it that a call needs one piece of text called `bookId`. The annotations say that the tool changes something, but doesn't destroy anything. The message flow below shows the tool in use.

### What is left out

The diagram leaves out elicitation, because it passes between the client and the server as part of another request. The specification also describes:

- **[Content types](https://modelcontextprotocol.io/specification/latest/server/tools#tool-result):** what a tool can return, including links to resources.
- **[Utilities](https://modelcontextprotocol.io/specification/latest/server/utilities/pagination):** long lists in parts, [caching](https://modelcontextprotocol.io/specification/latest/server/utilities/caching) and [suggestions](https://modelcontextprotocol.io/specification/latest/server/utilities/completion) while someone types.
- **[Extensions](https://modelcontextprotocol.io/extensions/overview):** optional additions, such as long-running tasks and interactive screens.
- **[Deprecated features](https://modelcontextprotocol.io/specification/latest/deprecated):** roots, sampling and logging still work, but new software shouldn't use them.

## Message flow

The client always asks, and the server answers. Here, a reader tells an assistant to reserve a book. The library has several branches, so its server has to ask where the reader will collect it.

```mermaid
sequenceDiagram
  participant U as User
  participant C as Client (in the host)
  participant S as Server
  opt to learn about the server first
    C->>S: server/discover
    S-->>C: DiscoverResult
  end
  C->>S: tools/list
  S-->>C: ListToolsResult
  Note over C: the model picks reserve_book
  C->>S: tools/call (id 3)
  S-->>C: InputRequiredResult (elicitation/create)
  C->>U: Which branch?
  U-->>C: Riverside
  C->>S: tools/call (id 4, with the answer)
  S-->>C: CallToolResult
```

Every server must support `server/discover`, but a client doesn't have to call it. The question to the user is an extra step, and most calls go straight from `tools/call` to `CallToolResult`. The specification also recommends that the application lets the user confirm a call, which isn't shown here.

### No session to keep

Each request stands alone. It carries the protocol version and the client's capabilities in a field called `_meta`, and the server must not rely on anything from earlier requests. Any copy of a busy server can therefore answer any request.

Versions before 2026-07-28 worked differently. They began with an `initialize` request that opened a session, and a server could send requests of its own. Both are gone from this version. If a server doesn't support the version in a request, it answers with an error that lists the ones it does support.

### Why the call is sent twice

The server can't pause and wait for the reader, because it keeps no session. Instead, it ends the first call with an `InputRequiredResult`:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "resultType": "input_required",
    "inputRequests": {
      "branch": {
        "method": "elicitation/create",
        "params": {
          "mode": "form",
          "message": "Where would you like to collect the book?",
          "requestedSchema": {
            "type": "object",
            "properties": {
              "branch": { "type": "string", "enum": ["Central", "Riverside"] }
            },
            "required": ["branch"]
          }
        }
      }
    },
    "requestState": "r7Kq2mZx"
  }
}
```

The client then sends the same call again with a new `id`, the answer in `inputResponses` and an exact copy of `requestState`. That last value is the server's note to itself about where it was, and the client must not try to read it. If the reader declines, the client says so in the same place.

### When something goes wrong

There are two kinds of error. If the request itself is wrong, for example because the tool doesn't exist, the answer is a JSON-RPC `error`. If the tool ran into a problem, such as a book that can't be reserved, the answer is a normal result with `isError` set to `true`. The model should see that second kind, because it can often correct the call and try again.

If the connection breaks before the answer arrives, the request is lost, and the client has to send it again with a new `id`. The server may already have done the work, so a tool that changes something should be able to cope with being called twice.

The flow leaves out [progress messages](https://modelcontextprotocol.io/specification/latest/basic/patterns/progress) during a long call, [notifications](https://modelcontextprotocol.io/specification/latest/basic/patterns/subscriptions) when a list or a resource changes, and [signing in](https://modelcontextprotocol.io/specification/latest/basic/authorization) to a remote server.
