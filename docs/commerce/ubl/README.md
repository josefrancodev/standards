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

Every document type has its own top-level element, and they all draw on one library of parts, such as `Party`, `Item` and `Price`. The diagram shows an invoice as the example.

```mermaid
classDiagram
  class Invoice {
    ID
    IssueDate
    DueDate
    DocumentCurrencyCode
    OrderReference
  }
  class SupplierParty
  class CustomerParty
  class Party {
    EndpointID
    PartyName
    PostalAddress
    PartyTaxScheme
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
  class MonetaryTotal {
    TaxExclusiveAmount
    TaxInclusiveAmount
    PayableAmount
  }

  Invoice --> "1" SupplierParty : AccountingSupplierParty
  Invoice --> "0..1" CustomerParty : AccountingCustomerParty
  Invoice --> "1" MonetaryTotal : LegalMonetaryTotal
  Invoice --> "1..*" InvoiceLine
  SupplierParty --> "0..1" Party
  CustomerParty --> "0..1" Party
  InvoiceLine --> "1" Item
  InvoiceLine --> "0..1" Price
```

`LineExtensionAmount` is the total for one line. The diagram leaves out taxes, discounts, deliveries and payment details, as well as the other 100 document types.
