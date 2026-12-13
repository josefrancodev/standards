# FIX

Financial Information eXchange is a messaging standard for electronic trading. It defines the messages that investors, brokers and exchanges send each other to place orders, report trades and share prices.

- **Documentation:** [FIX Protocol specification](https://fixtrading.org/standards/fix-protocol/), with a [machine-readable version](https://github.com/FIXTradingCommunity/orchestrations/tree/master/FIX%20Standard)
- **Publisher:** [FIX Trading Community](https://fixtrading.org/who-we-are/), a non-profit standards body
- **Version:** FIX Latest, extended through numbered extension packs ([EP314](https://orchimate.org/fixtrading/fix-latest), 13 November 2026). FIX 4.2 and 4.4 are still supported
- **License:** [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) for the specification, under [FIX's policies](https://fixtrading.org/policies/): free to read and share, but not to publish modified versions. The machine-readable version is under [Apache 2.0](https://github.com/FIXTradingCommunity/orchestrations/blob/master/LICENSE). See the note on patents below

## Purpose

Trading firms deal with many brokers and exchanges. FIX gives them one shared set of messages, so they don't need to build a different connection from scratch for each one.

## When to use it

Use it to send orders, receive trade confirmations or exchange market data with brokers and trading venues. It covers the whole life of a trade, from the first quote to the steps after the deal is done. For payments and account statements, use [ISO 20022](../iso-20022/README.md).

Firms rarely support every message or field, and many add their own. Get the rules of the firm you connect to, including which version it uses.

**Patents:** FIX describes its standards as free and open, but its explicit royalty-free patent licence is for members. For others, its policy summary says that holders of essential patents must make a licence available, without saying that it is free. Check the [full policy](https://fixtrading.org/policies/) if this matters to you.

## Context

Asset managers, brokers, exchanges and clearing houses use it, across shares, bonds, currencies and derivatives.

FIX is a family of standards. The messages can be written in several ways, including the original `tag=value` text, XML, JSON and a fast binary format. Separate session standards cover how two systems connect and recover lost messages.

## Data model

Trading by FIX is a conversation made of messages. An investor sends an order, and the broker or exchange answers each time something happens to it. FIX has well over a hundred message types, but they share one pattern: a header, then fields that each have a number, called a tag. Tag `55` is the symbol of the thing being traded, for example, in every message that has one. The diagram shows the messages for a single order.

```mermaid
classDiagram
  class StandardHeader {
    MsgType [35]
    SenderCompID [49]
    TargetCompID [56]
    MsgSeqNum [34]
    SendingTime [52]
  }
  class NewOrderSingle {
    ClOrdID [11]
    Side [54]
    OrdType [40]
    Price [44]
    TimeInForce [59]
  }
  class ExecutionReport {
    OrderID [37]
    ExecID [17]
    ExecType [150]
    OrdStatus [39]
    CumQty [14]
    LeavesQty [151]
  }
  class OrderCancelRequest {
    ClOrdID [11]
    OrigClOrdID [41]
  }
  class Instrument {
    Symbol [55]
    SecurityID [48]
    SecurityIDSource [22]
  }
  class OrderQtyData {
    OrderQty [38]
    CashOrderQty [152]
  }
  class Parties {
    PartyID [448]
    PartyIDSource [447]
    PartyRole [452]
  }

  ExecutionReport "*" --> "0..1" NewOrderSingle : answers, by ClOrdID
  OrderCancelRequest "*" --> "0..1" NewOrderSingle : cancels, by OrigClOrdID
  NewOrderSingle --> "1" StandardHeader
  NewOrderSingle --> "1" Instrument
  NewOrderSingle --> "1" OrderQtyData
  NewOrderSingle --> "0..*" Parties
```

The numbers in brackets are the tags. `Instrument`, `OrderQtyData` and `Parties` are components, which are groups of fields that many messages reuse. The reports and cancel requests have them too, as well as a header, but drawing them again would clutter the diagram. FIX doesn't define cardinalities between messages, so the two between the reports, the cancel requests and the order are inferred.

### Messages and sessions

The two sides of a FIX connection exchange messages in a session. Every header says what the message is (`MsgType`, for example `D` for a new order and `8` for an execution report), who sent it, and who it is for. `SenderCompID` and `TargetCompID` hold short codes for the two firms.

`MsgSeqNum` counts the messages sent in each direction. If message 41 arrives after message 39, the receiver knows that it missed one and [asks for it again](#when-a-message-is-missing). This matters because a lost fill would leave a firm believing that it owns fewer shares than it does. The counting carries on if the connection drops and is restored. Each message ends with a `CheckSum`, which helps to detect garbled text.

### Orders

An order is an instruction to trade. `NewOrderSingle` is an order for one instrument, such as "buy 1,000 shares of this company, and pay no more than 25.10 each". The main fields are:

- `Side`: `1` is buy and `2` is sell. A short sale, where the seller doesn't own the shares yet, has its own value, `5`.
- `OrdType`: a market order (`1`) has no price and accepts what the market offers. A limit order (`2`) sets the worst acceptable price in `Price`. A stop order (`3`) waits until trading reaches `StopPx`, then becomes a market order.
- `TimeInForce`: how long the order stays open. A day order (`0`, also the default) expires at the end of the trading day. Good till cancel (`1`) stays open until it is filled or cancelled. Immediate or cancel (`3`) takes what is available at once and cancels the rest, and fill or kill (`4`) must be filled completely at once or not at all.

The quantity can be a number of shares (`OrderQty`) or an approximate amount of money to spend (`CashOrderQty`).

### Instruments and parties

A `Symbol` such as a ticker is easy to read, but it may not be enough to identify a security. `SecurityID` holds a more precise code, and `SecurityIDSource` says which scheme it comes from, such as `4` for an ISIN. A bond, option or future needs more fields, for example its maturity date.

Several firms and people can be involved in one order: the trader who placed it, the broker that executes it, and the firm that clears it. FIX doesn't give each one its own field. `Parties` is a list, and `PartyRole` says what each entry does, such as `11` for the trader who originated the order, `1` for the executing firm and `4` for the clearing firm. New roles can then be added without changing the messages.

### Fills and the state of an order

An order is rarely finished in one step. A large one may be matched with several sellers at different prices, and each match is called a fill. The broker sends an `ExecutionReport` for every event, so one order usually has many reports.

Two fields are easy to confuse. `ExecType` says why this report was sent, and `OrdStatus` says what state the order is in now. Two reports in a row can both have the type "trade" (`F`), while the status moves from partially filled (`1`) to filled (`2`). Other common statuses are new (`0`), cancelled (`4`), rejected (`8`) and expired (`C`).

Three quantities show the progress. `LastQty` is the size of this fill, `CumQty` is the total filled so far, and `LeavesQty` is what is still open. While the order is active, `CumQty` and `LeavesQty` add up to `OrderQty`. `AvgPx` is the average price of all the fills.

### Changes and cancellations

Each side gives the order its own identifier. `ClOrdID` comes from the sender of the order, and `OrderID` from the broker or exchange. A request to change the order (`OrderCancelReplaceRequest`) or to cancel it (`OrderCancelRequest`) gets a new `ClOrdID`, and points back to the previous one with `OrigClOrdID`. The result is a chain of identifiers, while the broker can keep the same `OrderID`.

A request may arrive too late, because the order can be filled while the message is on its way. The sender must therefore wait for the answer: an execution report if the request succeeded, or an `OrderCancelReject` if it didn't.

### Example

A fund buys 1,000 shares with a limit of 25.10 euros. The broker accepts the order and fills it in two parts:

```text
8=FIXT.1.1|9=171|35=D|49=EXFUND|56=EXBROKER|34=12|52=20261214-09:30:00.000|
11=ORD-1|55=EXMP|54=1|60=20261214-09:30:00.000|38=1000|40=2|44=25.10|15=EUR|59=0|
453=1|448=TRADER-7|447=D|452=11|10=194|

8=FIXT.1.1|9=134|35=8|49=EXBROKER|56=EXFUND|34=40|52=20261214-09:30:00.120|
37=B-9001|17=E-1|11=ORD-1|150=0|39=0|55=EXMP|54=1|38=1000|14=0|151=1000|6=0|10=198|

8=FIXT.1.1|9=155|35=8|49=EXBROKER|56=EXFUND|34=41|52=20261214-09:31:07.450|
37=B-9001|17=E-2|11=ORD-1|150=F|39=1|55=EXMP|54=1|38=1000|32=400|31=25.08|14=400|151=600|6=25.08|10=204|

8=FIXT.1.1|9=155|35=8|49=EXBROKER|56=EXFUND|34=42|52=20261214-09:44:52.310|
37=B-9001|17=E-3|11=ORD-1|150=F|39=2|55=EXMP|54=1|38=1000|32=600|31=25.10|14=1000|151=0|6=25.092|10=195|
```

In real messages, the fields are separated by an invisible control character, shown here as `|`, and there are no line breaks. The first message is the order (`35=D`). `EXFUND` buys (`54=1`) with a limit (`40=2`, `44=25.10`), and the order is valid for the day (`59=0`). The line that starts with `453=1` is a list with one party, the trader (`452=11`).

The other three are execution reports (`35=8`) with the same `ClOrdID`. The first accepts the order, with 1,000 shares still open (`151=1000`). The second reports 400 shares at 25.08, which leaves 600. The third reports the last 600 at 25.10, so the order is now filled (`39=2`), at an average price of 25.092.

### What is left out

This section covers a single order, and only a few of the fields in each message. The specification is split into volumes by stage of the trade, which are free to download, and every message can be looked up in the [online message browser](https://orchimate.org/fixtrading/fix-latest/messages).

- **[Before the trade](https://fixtrading.org/packages/fix-latest-specification-pre-trade/):** indications of interest, quotes, market data, and reference data about instruments, markets and parties.
- **[Other kinds of order](https://fixtrading.org/packages/fix-latest-specification-trade/):** lists of orders, mass orders and cancellations, crosses, and orders with several legs.
- **[After the trade](https://fixtrading.org/packages/fix-latest-specification-post-trade/):** splitting a trade between accounts (allocation), confirmations, trade reports, settlement instructions, positions and collateral.
- **[Order states](https://fixtrading.org/packages/fix-latest-specification-order-state-changes/):** step-by-step scenarios for fills, changes, cancellations and rejections.
- **[Encodings](https://fixtrading.org/standards/technical-standards/):** the `tag=value` text used above, and the XML, JSON and binary alternatives.

## Message flow

This is the order from the example, with the session around it. The fund opens the connection, so it is the initiator, and the broker is the acceptor.

```mermaid
sequenceDiagram
  participant F as EXFUND
  participant B as EXBROKER
  F->>B: Logon
  B-->>F: Logon
  F->>B: NewOrderSingle (buy 1,000)
  B-->>F: ExecutionReport (new)
  loop while there is nothing else to send
    F->>B: Heartbeat
    B->>F: Heartbeat
  end
  B->>F: ExecutionReport (partially filled, 400)
  B->>F: ExecutionReport (filled, 600)
  F->>B: Logout
  B-->>F: Logout
```

A `Logon` must be the first message, and the session only starts when the broker answers with its own. If the broker doesn't recognise the fund, it closes the connection instead. Either side can end the session with a `Logout`, and waits for the other to confirm it. `Logon`, `Heartbeat` and `Logout` only look after the session, but they share its numbering with the orders and reports.

### Heartbeats

A quiet market and a broken connection look the same from outside. At logon, the two sides agree an interval, `HeartBtInt`. Whoever has sent nothing for that long sends a `Heartbeat`. A side that has heard nothing for a little longer sends a `TestRequest`, which the other must answer with a `Heartbeat`. If no answer comes, the connection counts as lost.

### When a message is missing

Here, the first fill gets lost on its way to the fund:

```mermaid
sequenceDiagram
  participant F as EXFUND
  participant B as EXBROKER
  B-xF: 41 ExecutionReport (400 filled)
  B->>F: 42 ExecutionReport (600 filled)
  Note over F: expected 41
  F->>B: ResendRequest (from 41)
  B->>F: 41 ExecutionReport, PossDupFlag=Y
  B->>F: 42 ExecutionReport, PossDupFlag=Y
```

The fund asks for everything from 41 onwards, by setting `EndSeqNo` to `0`. The broker sends the messages again with their original numbers. `PossDupFlag` warns that the fund may have seen them before, so that it doesn't count the second fill twice.

Some messages shouldn't be repeated, such as old heartbeats or an order whose price is out of date. The sender skips them with a `SequenceReset` that says which number comes next. A number that is lower than expected, without the flag, is a serious error. The session should then be ended and a person should look into it.

The flow leaves out the daily restart of the numbering, rejected messages and encryption. The [session standards](https://fixtrading.org/standards/fixsession/) cover the session in full.
