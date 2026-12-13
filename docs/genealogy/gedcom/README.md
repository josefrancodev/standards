# GEDCOM

A file format for exchanging family trees between genealogy programs. It records people, families and the events in their lives, along with the sources that support them.

- **Documentation:** [FamilySearch GEDCOM 7 specification](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html), with guides at [gedcom.io](https://gedcom.io/)
- **Publisher:** [FamilySearch](https://www.familysearch.org/), a service of The Church of Jesus Christ of Latter-day Saints
- **Version:** 7.0.18, 17 February 2026
- **License:** [Apache License 2.0](https://github.com/FamilySearch/GEDCOM/blob/main/LICENSE), which includes a patent licence from contributors. Anyone may [build software](https://gedcom.io/generalfaqs/) based on the specification

## Purpose

Family research can outlast the program it was recorded in. GEDCOM gives genealogy software a common format, so people can move their family tree to another program, share it with relatives or keep it for the long term.

## When to use it

Use it to import, export or archive family trees.

Check which version the other program reads. Version 7 and the earlier 5.5.1 are [generally not compatible](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html), so a file has to be converted between them. Many programs also add their [own extensions](https://gedcom.io/generalfaqs/), which others may not understand.

## Context

Genealogy programs and websites use it. Companies including Ancestry, MyHeritage and RootsMagic have [committed to adopting version 7](https://www.familysearch.org/en/GEDCOM/implementation-progress), but that doesn't mean that their products support it yet.

A family tree can be packed into a single GEDZIP file together with its photos and documents. GEDZIP is part of the same specification.

## Data model

A file is a list of records that point to each other. Names in GEDCOM are short tags, mostly of three or four letters:

- **Records:** `HEAD` is the file header, `INDI` a person, `FAM` a family, `SOUR` a source, `REPO` a place that holds sources, such as an archive, and `SUBM` whoever contributed the data.
- **People and families:** `BIRT` is a birth, `DEAT` a death, `MARR` a marriage and `DIV` a divorce. `HUSB` and `WIFE` point to the partners, and `CHIL` to a child.
- **Other details:** `GEDC` holds the GEDCOM version, `LANG` is the language, `TITL` the title, `AUTH` the author, `PUBL` the publication details, `ADDR` the address and `WWW` a web page.

```mermaid
classDiagram
  direction LR
  class HEAD {
    GEDC
    DATE
    LANG
  }
  class SUBM {
    NAME
    ADDR
    LANG
  }
  class FAM {
    MARR
    DIV
  }
  class INDI {
    NAME
    SEX
    BIRT
    DEAT
  }
  class SOUR {
    TITL
    AUTH
    PUBL
  }
  class REPO {
    NAME
    ADDR
    WWW
  }

  HEAD --> "0..1" SUBM : SUBM
  FAM --> "0..2" INDI : HUSB, WIFE
  FAM --> "0..*" INDI : CHIL
  INDI --> "0..*" SOUR : SOUR
  SOUR --> "0..*" REPO : REPO
```

The diagram combines `HUSB` and `WIFE` in one arrow, and a family can have at most one of each. These are historical names, and the specification says not to infer a partner's sex or gender from them. People also point back to their families, with `FAMS` for a family in which they are a partner and `FAMC` for one in which they are a child.

The diagram leaves out those return links, the records for media files and shared notes, and most events. Families and individual events can cite sources too.
