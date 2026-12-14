# A2A

A protocol with which one AI agent gives work to another, even if different organisations built them with different tools. The name stands for Agent2Agent.

- **Documentation:** [A2A specification](https://a2a-protocol.org/latest/specification/), with an [introduction](https://a2a-protocol.org/latest/)
- **Publisher:** [Agentic AI Foundation](https://aaif.io/projects), part of the Linux Foundation. Google created the protocol
- **Version:** [1.0.1](https://github.com/a2aproject/A2A/releases/tag/v1.0.1), 28 May 2026. It corrects 1.0.0, and agents call both versions `1.0`
- **License:** [Apache 2.0](https://github.com/a2aproject/A2A/blob/main/LICENSE), which includes a patent licence from its contributors

## Purpose

Suppose your assistant has to arrange something with another company, and that company has an agent of its own. The two need a way to find each other, agree on the work and pass the results back. A2A defines that, so nobody has to build a separate connection for each pair of agents. Neither agent has to show the other how it works inside.

## When to use it

Use it when the other side is an agent that makes its own decisions, may take hours and may come back with questions.

To give a model access to a tool or a database, use [MCP](../mcp/README.md). The two [work together](https://a2a-protocol.org/latest/topics/a2a-and-mcp/): an agent can accept a job over A2A and use MCP to reach the tools that it needs for it. If all your agents run inside one program, its own functions are simpler than a protocol.

## Context

Companies use it to connect agents across products and suppliers. The foundation [says](https://aaif.io/blog/a2a-joins-aaif) that more than 150 organisations support it, and that it is in use in areas such as supply chains and financial services.

The same operations can travel as [JSON-RPC](https://www.jsonrpc.org/specification), as gRPC or as plain [HTTP](../../web/http/README.md) with JSON. Agents can sign in to each other with existing methods, including [OAuth 2.0](../../identity/oauth-2/README.md) and [OpenID Connect](../../identity/openid-connect/README.md).

## Data model

An agent publishes a card that says what it can do. Another agent reads the card and sends a message, which usually starts a task. The task keeps track of the work, and its results are called artifacts.

```mermaid
classDiagram
  class AgentCard {
    name
    description
    version
    capabilities
    securitySchemes
  }
  class AgentInterface {
    url
    protocolBinding
    protocolVersion
  }
  class AgentSkill {
    id
    name
    description
    tags
  }
  class Task {
    id
    contextId
    status
  }
  class Message {
    messageId
    role
    taskId
    contextId
  }
  class Artifact {
    artifactId
    name
  }
  class Part {
    text, raw, url or data
    mediaType
    filename
  }

  AgentCard "1" --> "1..*" AgentInterface : is reached at
  AgentCard "1" --> "1..*" AgentSkill : lists
  AgentSkill ..> Task : describes the work in
  Message "0..*" --> "0..1" Task : starts or continues
  Task "1" --> "0..*" Artifact : produces
  Message "1" --> "1..*" Part : contains
  Artifact "1" --> "1..*" Part : contains
```

The names are the standard's own, and the relation labels are descriptions. The dashed line is only an explanation: a task has no field that names a skill.

### The Agent Card

The card is a JSON document that works like a business card. Agents usually publish it at a fixed address on their site, `/.well-known/agent-card.json`, so that others can find it.

Its `skills` say what the agent is good at, in words and with examples. They are descriptions for choosing an agent, and you can't call them like functions. They also have nothing to do with the folders of [Agent Skills](../agent-skills/README.md).

`supportedInterfaces` lists the addresses where the agent can be reached and the form of the protocol at each one, with the preferred one first. `securitySchemes` says how to sign in. `capabilities` lists optional features, such as sending updates while the agent works.

### Tasks and their states

A task is one piece of work. The agent that does the work creates it and gives it an `id`. Its `status` holds one of these states:

- `TASK_STATE_SUBMITTED` and `TASK_STATE_WORKING`: the work has been accepted or is under way
- `TASK_STATE_INPUT_REQUIRED` and `TASK_STATE_AUTH_REQUIRED`: the work is waiting for an answer or for permission
- `TASK_STATE_COMPLETED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED` and `TASK_STATE_REJECTED`: the work is over

A task that is over can't be reopened. To ask for a change, the client sends a message that starts a new task. Both can share a `contextId`, which marks them as parts of the same conversation.

For a simple question, an agent can answer with a message and create no task at all.

### Messages, artifacts and parts

Messages are the conversation, and artifacts are the results. If an agent asks which edition you want, that is a message. The document that it delivers is an artifact. The standard asks agents to keep the two apart, because messages may not be kept, so a result sent as a message can get lost.

A message's `role` is `ROLE_USER` if it comes from the client and `ROLE_AGENT` if it comes from the agent that does the work. The "user" is often another program.

Both are made of parts. Each part holds exactly one thing: `text`, a file as `raw` bytes, a `url` that points to a file, or structured `data`.

### Example

A library's assistant has asked the agent of a university library for a loan. This is the finished task:

```json
{
  "id": "task-482",
  "contextId": "ctx-17",
  "status": {
    "state": "TASK_STATE_COMPLETED",
    "timestamp": "2026-11-03T15:20:00Z"
  },
  "artifacts": [
    {
      "artifactId": "loan-1",
      "name": "Loan confirmation",
      "parts": [
        { "text": "The book will arrive on 9 November." },
        {
          "data": { "loanNumber": "L-2051", "dueDate": "2026-12-07" },
          "mediaType": "application/json"
        }
      ]
    }
  ]
}
```

The state says that the work is over. There is one artifact, the confirmation, and it has two parts. The first is text that the assistant can show to the reader, and the second has the same loan as data that the library's own system can store.

### What is left out

The specification also describes [ways to sign in](https://a2a-protocol.org/latest/specification/#45-security-objects), [signatures](https://a2a-protocol.org/latest/specification/#84-agent-card-signing) that prove who wrote a card, a [longer card](https://a2a-protocol.org/latest/specification/#3111-get-extended-agent-card) for clients that have signed in, and [extensions](https://a2a-protocol.org/latest/specification/#46-extensions) that add to the protocol.

## Message flow

The agent that asks is the client, and the one that does the work is the remote agent. Here is how the loan in the example came about.

```mermaid
sequenceDiagram
  participant C as Client (library's assistant)
  participant R as Remote agent (university library)
  C->>R: GET /.well-known/agent-card.json
  R-->>C: AgentCard
  C->>R: SendMessage "Please lend us this book"
  R-->>C: Task (INPUT_REQUIRED) "Which edition?"
  C->>R: SendMessage "The second" (same taskId, returnImmediately)
  R-->>C: Task (WORKING)
  loop until the task is over
    C->>R: GetTask
    R-->>C: Task (WORKING, at last COMPLETED)
  end
```

The operations have the standard's own names. The states are shortened here, so `WORKING` stands for `TASK_STATE_WORKING`. Only `SendMessage` is needed for the simplest exchange. The client may know the card already, and the agent may have no questions.

### Questions along the way

When the remote agent needs to know something, it sets the state to `TASK_STATE_INPUT_REQUIRED` and puts its question in the status. The client answers with a new message that has the same `taskId`, and the work goes on. Without the `taskId`, the agent could take the answer for a new request.

`TASK_STATE_AUTH_REQUIRED` is similar, but the agent needs permission for something, such as a payment. The permission itself should normally travel by another route, outside these messages.

### Waiting for a long task

By default, `SendMessage` gives its answer only when the task is over or is waiting for the client. That can take too long, so the client can set `returnImmediately` and follow the task in one of three ways:

- **Asking again:** the client calls `GetTask` from time to time, as in the diagram. This always works.
- **Streaming:** the client keeps a connection open with `SendStreamingMessage` or `SubscribeToTask`, and receives each change as it happens.
- **Push notifications:** the remote agent calls a web address of the client when something changes. This suits work that takes hours or days.

The last two are optional, and the card says whether the agent has them.

### When a message is lost

The client can't tell whether its message or the answer was lost. Sending it again with the same `messageId` lets the agent notice the repeat, but agents don't have to check for that. Before repeating a request that costs money, the client can look for the task with `ListTasks`. Reading a task again with `GetTask` is always safe.

The flow leaves out [cancelling a task](https://a2a-protocol.org/latest/specification/#315-cancel-task), the [events in a stream](https://a2a-protocol.org/latest/specification/#42-streaming-events) and the [setup of push notifications](https://a2a-protocol.org/latest/specification/#43-push-notification-objects).
