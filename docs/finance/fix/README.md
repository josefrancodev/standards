# FIX

Financial Information eXchange is a messaging standard for electronic trading. It defines the messages that investors, brokers and exchanges send each other to place orders, report trades and share prices.

- **Documentation:** [FIX Protocol specification](https://fixtrading.org/standards/fix-protocol/), with a [machine-readable version](https://github.com/FIXTradingCommunity/orchestrations/tree/master/FIX%20Standard)
- **Publisher:** [FIX Trading Community](https://fixtrading.org/who-we-are/), a non-profit standards body
- **Version:** FIX Latest, extended through numbered extension packs (EP313 as of November 2026). FIX 4.2 and 4.4 are still supported
- **License:** free to read, under [FIX's own terms](https://fixtrading.org/policies/), which don't allow adapted versions of the specification. The machine-readable version is under [Apache 2.0](https://github.com/FIXTradingCommunity/orchestrations/blob/master/LICENSE). See the note on patents below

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

Every message starts with the same header, followed by fields that each have a number, or tag. For example, `55` is the symbol and `54` is the side, buy or sell. The diagram shows the most familiar exchange: one firm sends an order, and the other answers with reports as the order is accepted, filled or rejected.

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
    OrdStatus [39]
    CumQty [14]
    AvgPx [6]
  }
  class Instrument {
    Symbol [55]
    SecurityID [48]
    SecurityType [167]
  }
  class OrderQtyData {
    OrderQty [38]
    CashOrderQty [152]
  }
  class Parties {
    PartyID [448]
    PartyRole [452]
  }

  ExecutionReport --> NewOrderSingle : answers, by ClOrdID
  NewOrderSingle --> "1" StandardHeader
  NewOrderSingle --> "1" Instrument
  NewOrderSingle --> "1" OrderQtyData
  NewOrderSingle --> "0..*" Parties
```

The numbers in brackets are the tags. An execution report also has a header, an instrument, quantities and parties, which aren't drawn again. The diagram leaves out the closing checksum, most fields, and the messages for quotes, market data, cancellations and post-trade steps.
