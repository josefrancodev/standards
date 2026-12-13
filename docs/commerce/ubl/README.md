# UBL

Universal Business Language is a set of standard XML documents for trade, such as orders, invoices, catalogues and delivery notes. Version 2.5 defines 101 document types built from shared parts.

- **Documentation:** [UBL 2.5](https://docs.oasis-open.org/ubl/UBL-2.5.html), with [all versions](https://docs.oasis-open.org/ubl/)
- **Publisher:** OASIS, through its [UBL committee](https://www.oasis-open.org/committees/ubl/ipr.php)
- **Version:** 2.5, 12 August 2026
- **License:** free to copy and use, but not to modify. Under the [OASIS IPR policy](https://www.oasis-open.org/policies-guidelines/ipr/), in "RF on Limited Terms" mode, committee participants license their essential patents without charge

## Purpose

When two companies trade, each one's software has its own idea of what an invoice or an order looks like. Someone then has to retype the document, or build a converter for every partner. UBL gives both sides the same documents with the same field names, so their systems can exchange them directly.

## When to use it

Use it to exchange business documents with other organisations, such as electronic invoices and orders. It also covers tendering and freight.

Few fields are mandatory, so partners usually need to agree on which ones to fill in and how. Find out whether your country or network has a profile that settles this before you start. UBL documents aren't payment instructions, which is what [ISO 20022](../../finance/iso-20022/README.md) is for.

## Context

[Peppol BIS Billing](https://docs.peppol.eu/poacc/billing/3.0/), a profile for electronic invoices, uses UBL invoices and credit notes and follows the EN 16931 model.

A document that conforms to one 2.x version also conforms to the later ones.

## Data model

Trade leaves a trail of documents: an order, a note that the goods have left, an invoice, a confirmation of payment. UBL has a type for each, and builds them all from one library of parts, such as `Party`, `Item` and `Price`. A company's address, for example, looks the same in an order as in an invoice. The diagram shows an invoice as the example.

```mermaid
classDiagram
  class Invoice {
    ID
    IssueDate
    DueDate
    DocumentCurrencyCode
  }
  class OrderReference {
    ID
    IssueDate
  }
  class SupplierParty {
    CustomerAssignedAccountID
  }
  class CustomerParty {
    SupplierAssignedAccountID
  }
  class Party {
    PartyName
    PostalAddress
    PartyTaxScheme
    PartyLegalEntity
  }
  class PaymentMeans {
    PaymentMeansCode
    PayeeFinancialAccount
  }
  class InvoiceLine {
    ID
    InvoicedQuantity
    LineExtensionAmount
  }
  class Item {
    Name
    Description
    SellersItemIdentification
  }
  class Price {
    PriceAmount
    BaseQuantity
  }
  class TaxTotal {
    TaxAmount
    TaxSubtotal
  }
  class MonetaryTotal {
    LineExtensionAmount
    TaxExclusiveAmount
    TaxInclusiveAmount
    PayableAmount
  }

  OrderReference "0..1" <-- Invoice
  PaymentMeans "0..*" <-- Invoice
  TaxTotal "0..*" <-- Invoice
  MonetaryTotal "1" <-- Invoice : LegalMonetaryTotal
  Invoice --> "1" SupplierParty : AccountingSupplierParty
  Invoice --> "0..1" CustomerParty : AccountingCustomerParty
  Invoice --> "1..*" InvoiceLine
  SupplierParty --> "0..1" Party
  CustomerParty --> "0..1" Party
  InvoiceLine --> "1" Item
  InvoiceLine --> "0..1" Price
```

Some parts are reused under a name that says what they do here. The invoice has an `AccountingSupplierParty`, for example, which has the structure of a `SupplierParty`. Those names are on the lines.

### From order to invoice

An invoice is a request for payment. It usually comes near the end of a process that UBL covers from the start, with documents for the order, the delivery and any corrections. The [message flow](#message-flow) shows them in order.

The documents point to each other instead of repeating everything. `OrderReference` holds the number of the buyer's order, and each invoice line can refer to a line of that order. With these references, the buyer's software can check that the company is paying for what it ordered and received.

### Who is involved

A `Party` is any person or organisation, with its name, address, tax registration and legal details. What it does depends on the document, so UBL separates the party from its role. The same description of a company works whether it is buying or selling.

The two roles on an invoice are the accounting supplier, which claims the payment, and the accounting customer, which has to settle it. They are often the seller and the buyer, but not always. If a branch office orders desks and the head office pays for them, the branch is the buyer and the head office is the accounting customer. In such cases, the invoice can name the buyer, the seller and the party to be paid separately.

### Lines, items and prices

An invoice has at least one line, and each line charges for one thing. `InvoicedQuantity` says how many, with a code for the unit of measure. The `Item` says what it is, which can be a product or a service. An item can have several identifiers, because the seller, the buyer and the manufacturer each have their own number for it.

`Price` is the price for one unit, or for the number in `BaseQuantity`. Screws might cost 4 euros per 100, for example. `LineExtensionAmount` is the total for the line: the quantity times the price, after discounts and charges on that line, and before tax.

### Taxes and totals

UBL has no tax rates or rules of its own. It only has places to put the results, because the rules differ between countries. `TaxTotal` holds the amount for one kind of tax, such as VAT. Its subtotals show the amount at each rate, which matters when an invoice mixes goods with different rates.

`LegalMonetaryTotal` adds everything up, in steps:

1. `LineExtensionAmount` is the sum of the lines.
2. `TaxExclusiveAmount` is that sum after discounts and charges on the whole invoice, still before tax.
3. `TaxInclusiveAmount` adds the tax.
4. `PayableAmount` is what is left to pay, after any amount paid in advance. It is the only one of the four that the schema requires.

The schema checks that these fields have the right form, but not that the sums are right. Profiles such as the one for Peppol add rules for that.

`PaymentMeans` says how the customer can pay, for example by credit transfer to a given account. The payment itself is made outside UBL, for example with an [ISO 20022](../../finance/iso-20022/README.md#example) message.

### Example

A toolmaker invoices a garden centre for 20 spades. This is a complete document, but it has only a few of the fields that a real one would need:

```xml
<Invoice xmlns="urn:oasis:names:specification:ubl:schema:xsd:Invoice-2"
  xmlns:cac="urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2"
  xmlns:cbc="urn:oasis:names:specification:ubl:schema:xsd:CommonBasicComponents-2">
  <cbc:ID>INV-1042</cbc:ID>
  <cbc:IssueDate>2026-11-16</cbc:IssueDate><cbc:DueDate>2026-12-16</cbc:DueDate>
  <cac:OrderReference><cbc:ID>PO-77</cbc:ID></cac:OrderReference>
  <cac:AccountingSupplierParty><cac:Party><cac:PartyName>
    <cbc:Name>Example Tools GmbH</cbc:Name>
  </cac:PartyName></cac:Party></cac:AccountingSupplierParty>
  <cac:AccountingCustomerParty><cac:Party><cac:PartyName>
    <cbc:Name>Example Garden Centre</cbc:Name>
  </cac:PartyName></cac:Party></cac:AccountingCustomerParty>
  <cac:TaxTotal><cbc:TaxAmount currencyID="EUR">95.00</cbc:TaxAmount></cac:TaxTotal>
  <cac:LegalMonetaryTotal>
    <cbc:TaxExclusiveAmount currencyID="EUR">500.00</cbc:TaxExclusiveAmount>
    <cbc:TaxInclusiveAmount currencyID="EUR">595.00</cbc:TaxInclusiveAmount>
    <cbc:PayableAmount currencyID="EUR">595.00</cbc:PayableAmount>
  </cac:LegalMonetaryTotal>
  <cac:InvoiceLine>
    <cbc:ID>1</cbc:ID><cbc:InvoicedQuantity unitCode="EA">20</cbc:InvoicedQuantity>
    <cbc:LineExtensionAmount currencyID="EUR">500.00</cbc:LineExtensionAmount>
    <cac:Item><cbc:Name>Garden spade</cbc:Name></cac:Item>
    <cac:Price><cbc:PriceAmount currencyID="EUR">25.00</cbc:PriceAmount></cac:Price>
  </cac:InvoiceLine>
</Invoice>
```

The prefixes tell two kinds of element apart. `cbc` marks a single value, such as a date, and `cac` marks a group of other elements, such as a party. The only line is for 20 spades (`EA` is the code for "each") at 25 euros, so it comes to 500 euros. Tax of 95 euros, at a rate of 19%, brings the total to 595. Nothing was paid in advance, so the whole amount is payable by 16 December 2026. The invoice answers the garden centre's order `PO-77`. The [ISO 20022 page](../../finance/iso-20022/README.md#example) shows the payment.

### What is left out

This section covers one document type, and only its core. An invoice can also hold discounts, deliveries, payment terms and attachments. The specification groups the other document types by the stage of trade they belong to:

- **[Planning](https://docs.oasis-open.org/ubl/UBL-2.5.html#S-PLAN):** joint planning and sales forecasts, shared between trading partners.
- **[Procurement](https://docs.oasis-open.org/ubl/UBL-2.5.html#S-PROCUREMENT):** tenders, catalogues, quotations, orders and the restocking of goods.
- **[Delivery](https://docs.oasis-open.org/ubl/UBL-2.5.html#S-DELIVER):** despatch and receipt, freight documents such as waybills, and customs declarations.
- **[Payment](https://docs.oasis-open.org/ubl/UBL-2.5.html#S-PAY):** credit and debit notes, reminders, account statements and remittance advice.
- **[Business directories and agreements](https://docs.oasis-open.org/ubl/UBL-2.5.html#S-BUSINESS-DIRECTORY-AND-AGREEMENTS):** what a company can exchange electronically, and on what terms.

The [list of document types](https://docs.oasis-open.org/ubl/UBL-2.5.html#S-UBL-2.5-DOCUMENT-SCHEMAS) has the schema for each one. UBL can also be [extended](https://docs.oasis-open.org/ubl/UBL-2.5.html#S-EXTENSION-METHODOLOGY-AND-VALIDATION) with fields of your own.

## Message flow

This is the sale behind the example invoice, from the garden centre's order to the toolmaker's request for payment. The last two messages are only needed if there is a problem.

```mermaid
sequenceDiagram
  participant B as Garden centre (buyer)
  participant S as Toolmaker (seller)
  B->>S: Order PO-77
  S-->>B: OrderResponse
  S->>B: DespatchAdvice
  Note over B,S: the goods travel
  B->>S: ReceiptAdvice
  S->>B: Invoice INV-1042
  opt something is wrong with the goods or the invoice
    B->>S: InvoiceStatusResponse
    S->>B: CreditNote
  end
```

UBL describes these processes, but doesn't force anyone to follow all of them. Many companies only exchange invoices. Its documents also don't say how they travel, so the partners or their network choose that.

### Agreeing on the order

An `Order` is a proposal until the seller answers. The `OrderResponse` can accept it, reject it, or propose changes such as another delivery date. It then describes the whole order as the seller sees it, and not only the differences.

The buyer can change an agreed order with an `OrderChange`, or withdraw it with an `OrderCancellation`. The contract decides until when this is possible. It may be too late once the goods are being made or are on their way.

### Delivery and payment

The `DespatchAdvice` says what was sent, and the `ReceiptAdvice` says what arrived, including anything missing or damaged. In practice, companies often use only one of the two.

The invoice can follow either of them. If it comes after the despatch, the seller doesn't yet know what arrived, so a mistake is corrected afterwards. The buyer can object with an `InvoiceStatusResponse`, and the seller lowers the amount with a `CreditNote`. An invoice that waits for the receipt can be right the first time. UBL also allows invoices to be sent in advance.

The flow leaves out everything before the order, such as catalogues and quotations, and cases in which the customer writes the invoice. The specification describes [ordering](https://docs.oasis-open.org/ubl/UBL-2.5.html#S-ORDERING-POST-AWARD), [fulfilment](https://docs.oasis-open.org/ubl/UBL-2.5.html#S-FULFILMENT-INTRODUCTION) and [billing](https://docs.oasis-open.org/ubl/UBL-2.5.html#S-BILLING) in detail.
