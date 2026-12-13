# ISO 20022

A common language for financial messages. It consists of a method for defining messages and a public catalogue of messages built with it, covering payments, securities, trade, cards and foreign exchange.

- **Documentation:** [message definitions](https://www.iso20022.org/iso-20022-message-definitions) and [data dictionary](https://www.iso20022.org/understanding-data-dictionary)
- **Publisher:** ISO, with the catalogue run by the [ISO 20022 Registration Authority](https://www.iso20022.org/about-iso-20022)
- **Version:** each message has its own, shown in its name, such as `pacs.008.001.09`. The method is at [ISO 20022-1:2026](https://www.iso.org/standard/20022-1)
- **License:** the messages, schemas and dictionary are free to download, with a [royalty-free licence](https://www.iso20022.org/intellectual-property-rights) to use them. The ISO documents that define the method are sold

## Purpose

Banks and payment systems long used many different formats, some of which left little room for details such as a full address or an invoice number. ISO 20022 gives them one shared set of concepts and richer, structured messages, so payments need less manual handling and are easier to check.

## When to use it

Use it to exchange payments, account statements and other financial messages with banks, payment systems and securities services. The free catalogue is enough to implement the messages. The paid documents matter mainly to people who design new ones.

The general schemas aren't enough on their own. Each network publishes its own stricter rules on which fields to use, so get the guidelines for the one you connect to. For company accounts and other reports, use [XBRL](../xbrl/README.md).

## Context

Banks, central banks, payment systems and their software suppliers use it. The US Fedwire Funds Service [moved to it](https://www.frbservices.org/resources/financial-services/wires/fedwire-services-frequently-asked-questions/fedwire-service-iso-20022-faq/format-faq/) on 14 July 2025. On 22 November 2025, Swift [ended the transition period](https://www.swift.com/standards/iso-20022/iso-20022-faqs/implementation) in which banks could still use its older format for cross-border payment instructions, with a few exceptions.

Although the messages are often called ISO standards, the [official FAQ](https://www.iso20022.org/faq) points out that only the method behind them is one.

## Data model

Every message has its own structure, built from shared components. The diagram shows one of the best known: `pacs.008`, which one bank sends to another to move a customer's money. The debtor pays, the creditor is paid, and an agent is the bank of either one. A message can carry several transfers.

```mermaid
classDiagram
  class Message["FIToFICustomerCreditTransfer"]
  class GroupHeader {
    MessageIdentification
    CreationDateTime
    NumberOfTransactions
    SettlementInformation
  }
  class Transfer["CreditTransferTransactionInformation"] {
    InterbankSettlementAmount
    InterbankSettlementDate
    ChargeBearer
    Purpose
  }
  class PaymentIdentification {
    EndToEndIdentification
    TransactionIdentification
    UETR
  }
  class Party {
    Name
    PostalAddress
    Identification
  }
  class Agent {
    BICFI
    LEI
    Name
  }
  class RemittanceInformation {
    Unstructured
    Structured
  }

  Message --> "1" GroupHeader
  Message --> "1..*" Transfer
  Transfer --> "1" PaymentIdentification
  Transfer --> "1" Party : Debtor
  Transfer --> "1" Party : Creditor
  Transfer --> "1" Agent : DebtorAgent
  Transfer --> "1" Agent : CreditorAgent
  Transfer --> "0..1" RemittanceInformation
```

The diagram is based on version 09 of the message, and newer versions exist. `Party` and `Agent` are simplified names for longer component names, and the XML itself uses short tags, such as `Dbtr` for the debtor. Accounts, intermediary banks, exchange rates, charges, tax and regulatory details are left out.
