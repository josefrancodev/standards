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

ISO 20022 works like a construction kit. A public dictionary defines reusable parts, such as a party, an account or an amount, and each message is assembled from them. A person or company is described in much the same way in every message, for example.

The diagram shows one of the best known messages, `pacs.008`. One bank sends it to another to move a customer's money. The debtor pays, the creditor is paid, and an agent is a bank that acts in the payment.

```mermaid
classDiagram
  class Message["FIToFICustomerCreditTransfer"]
  class GroupHeader {
    MessageIdentification
    CreationDateTime
    NumberOfTransactions
  }
  class SettlementInformation {
    SettlementMethod
    ClearingSystem
  }
  class Transfer["CreditTransferTransactionInformation"] {
    InterbankSettlementAmount
    InterbankSettlementDate
    InstructedAmount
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
  class Account {
    Identification
    Currency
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
  GroupHeader --> "1" SettlementInformation
  Transfer --> "1" PaymentIdentification
  Transfer --> "2" Party : Debtor, Creditor
  Transfer --> "0..2" Account : DebtorAccount, CreditorAccount
  Transfer --> "2" Agent : DebtorAgent, CreditorAgent
  Transfer --> "0..1" RemittanceInformation
```

The diagram is based on version 09 of the message, and newer versions exist. `Party`, `Account` and `Agent` are simplified names for longer component names. Each pair of roles is drawn as one line, so `2` means one debtor and one creditor.

### Messages and their names

The catalogue sorts messages into business areas, each with a four-letter code. The code starts the name of every message. In `pacs.008.001.09`, `pacs` is payments clearing and settlement, `008` is the customer credit transfer, `001` is the variant and `09` is the version.

One payment usually needs several messages, because each step has its own. Two other areas play a part: `pain` is payments initiation, between a customer and a bank, and `camt` is cash management, which includes account statements. The [message flow](#message-flow) shows how they follow each other. The same details travel through the whole chain, so the supplier sees the reference that the company entered at the start.

### The people and the banks

A debtor is the party that owes the money, and a creditor is the party it is owed to. Neither word suggests a problem. Someone who buys a coffee by bank transfer is a debtor too. If one company pays on behalf of another, `UltimateDebtor` names the one that really owes the money, and `UltimateCreditor` does the same on the other side.

Each has an agent, the bank that holds the account. The `BICFI` is the bank's identifier code, and `LEI` is a global identifier for legal entities. When the two banks don't deal with each other directly, up to three intermediary agents can sit between them.

Two other roles describe a single hop. The instructing agent sends this message, and the instructed agent receives it. They change at each step, while the debtor, the creditor and their agents stay the same.

### Amounts, dates and charges

`InterbankSettlementAmount` is what moves between the two banks that exchange the message, and `InterbankSettlementDate` is the day it moves. `InstructedAmount` is what the customer asked to pay. The two can differ when a bank deducts a fee or the currency is converted, and then the message also gives the exchange rate or the charges.

`ChargeBearer` says who pays the banks' fees:

- `DEBT`: the debtor pays them all, so the creditor should receive the full amount
- `CRED`: the creditor pays them all
- `SHAR`: the debtor pays those on the sending side, and the creditor those on the receiving side
- `SLEV`: the rules of the payment scheme decide

### Settlement

A message is only information, and the banks still have to move the money. `SettlementMethod` says how they do it. With `CLRG`, it goes through a clearing system that both banks can reach. With `INDA` or `INGA`, one bank holds an account for the other and books the payment there. With `COVE`, the `pacs.008` carries the details to the creditor's bank, and the money follows by another route, in a separate `pacs.009` message between banks.

A bank can put several transfers in one message. They share the group header, which holds their number and how they are settled.

### References and the reason for payment

References let everyone find the same payment in their own systems. `EndToEndIdentification` is chosen by the customer who starts the payment and is passed on unchanged to the creditor. `TransactionIdentification` is assigned by the first bank, for use between banks. The `UETR` is a universally unique identifier, with which a payment can be followed from end to end.

`RemittanceInformation` tells the creditor what is being paid, so that a payment can be matched to an invoice. It can be free text (`Unstructured`), or separate fields for the type, number and amount of each document (`Structured`), which software can match without guessing. `Purpose` gives the customers a reason for the payment, such as a salary. The banks in between don't act on it.

### Example

A garden centre pays the supplier's invoice that is shown on the [UBL page](../../commerce/ubl/README.md#example). This is the complete message from its bank to the supplier's bank:

```xml
<Document xmlns="urn:iso:std:iso:20022:tech:xsd:pacs.008.001.09">
  <FIToFICstmrCdtTrf>
    <GrpHdr>
      <MsgId>MSG-20261214-001</MsgId><CreDtTm>2026-12-14T09:05:00Z</CreDtTm>
      <NbOfTxs>1</NbOfTxs><SttlmInf><SttlmMtd>CLRG</SttlmMtd></SttlmInf>
    </GrpHdr>
    <CdtTrfTxInf>
      <PmtId><EndToEndId>PAY-2026-88</EndToEndId><TxId>TX-5501</TxId></PmtId>
      <IntrBkSttlmAmt Ccy="EUR">595.00</IntrBkSttlmAmt>
      <IntrBkSttlmDt>2026-12-14</IntrBkSttlmDt>
      <ChrgBr>SLEV</ChrgBr>
      <Dbtr><Nm>Example Garden Centre</Nm></Dbtr>
      <DbtrAcct><Id><IBAN>DE07000000000000007700</IBAN></Id></DbtrAcct>
      <DbtrAgt><FinInstnId><BICFI>EXMPDE20</BICFI></FinInstnId></DbtrAgt>
      <CdtrAgt><FinInstnId><BICFI>SMPLDE20</BICFI></FinInstnId></CdtrAgt>
      <Cdtr><Nm>Example Tools GmbH</Nm></Cdtr>
      <CdtrAcct><Id><IBAN>DE32000000000000001042</IBAN></Id></CdtrAcct>
      <RmtInf><Strd><RfrdDocInf>
        <Tp><CdOrPrtry><Cd>CINV</Cd></CdOrPrtry></Tp><Nb>INV-1042</Nb>
      </RfrdDocInf></Strd></RmtInf>
    </CdtTrfTxInf>
  </FIToFICstmrCdtTrf>
</Document>
```

The XML uses shortened names, such as `Dbtr` for the debtor and `CdtrAgt` for the creditor's agent. The message holds one transfer (`NbOfTxs`) of 595 euros, settled through a clearing system on 14 December 2026. The remittance information is structured: a commercial invoice (`CINV`) with the number `INV-1042`. The supplier's software can use it to mark that invoice as paid. The account numbers and bank codes are made up.

### What is left out

The tour covers one message. It leaves out some of its parts, such as tax, regulatory reporting and instructions to the banks, and the business application header, which can travel with a message to say who sent it and who it is for. The [list of business areas](https://www.iso20022.org/sites/default/files/media/file/ISO20022_BusinessAreas.pdf) (PDF) describes every area in a line each, and the [catalogue](https://www.iso20022.org/iso-20022-message-definitions) has the messages themselves. The main groups are:

- **Payments and cash:** besides `pain`, `pacs` and `camt`, `remt` sends remittance details on their own.
- **Cards:** `caaa` covers the messages between a shop and its acquirer, the firm that processes its card payments. `cain` covers those between the acquirer and the card issuer. Others cover cash machines, terminals and fees.
- **Securities:** orders and trades (`setr`), clearing (`secl`), settlement (`sese`), holdings (`semt`) and events such as dividends and votes (`seev`).
- **Foreign exchange:** trades (`fxtr`) and their reporting (`fxmt`).
- **Trade services:** messages that support trade finance (`tsin`, `tsrv` and `tsmt`).
- **General:** opening and maintaining accounts (`acmt`), reports to authorities (`auth`), collateral (`colr`) and reference data (`reda`).

## Message flow

The example payment passes through four parties: the garden centre (the debtor), its bank, the supplier's bank, and the supplier (the creditor).

```mermaid
sequenceDiagram
  participant D as Garden centre
  participant DA as Its bank
  participant CA as Supplier's bank
  participant C as Supplier
  D->>DA: pain.001 (please pay)
  DA-->>D: pain.002 (status)
  DA->>CA: pacs.008 (customer transfer)
  CA-->>DA: pacs.002 (status)
  Note over DA,CA: the money moves between the banks
  CA->>C: camt.054 (you have been paid)
  DA->>D: camt.053 (account statement)
```

This is a typical chain. ISO 20022 says what each message is for and who sends it to whom, but the payment system and the agreements between the banks decide which ones are used and when. Many leave out some of the status messages, for example, or place a clearing system between the two banks.

### Instructions and reports

`pain.001` and `pacs.008` ask for something to happen. The others report on it. A status message goes back one step, to whoever sent the instruction, so each bank only answers its neighbour. It carries a code, such as `ACSC` when settlement on the debtor's account is complete, or `RJCT` when the payment is rejected. A rejection also gives the reason.

The last two messages are about accounts. `camt.054` tells the account owner about single entries, while `camt.053` is the statement with all the entries of a period.

### When a payment fails

What happens depends on whether the money has moved. Before settlement, the supplier's bank can reject the payment with a negative `pacs.002`, for example because the account number is wrong, and nothing has to be paid back. After settlement, a rejection is too late. The bank has to send the money back as a new transfer, with a `pacs.004` (payment return) that refers to the original.

If no status arrives, a bank can ask for one with `pacs.028`. The flow leaves this out, along with requests to cancel a payment and payments that pass through other banks. The [catalogue](https://www.iso20022.org/iso-20022-message-definitions) describes each message and when to use it.
