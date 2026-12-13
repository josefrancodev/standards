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

A family tree file is a list of records about people, families and the sources that mention them. Each record has an identifier, and other records point to it. Events such as births sit inside the record of the person or family they belong to.

```mermaid
classDiagram
  class HEAD["HEAD (file header)"] {
    GEDC
    DATE
    LANG
  }
  class SUBM["SUBM (submitter)"] {
    NAME
    ADDR
    LANG
  }
  class FAM["FAM (family)"] {
    MARR
    DIV
    RESI
  }
  class INDI["INDI (individual)"] {
    NAME
    SEX
    BIRT
    DEAT
    OCCU
  }
  class EVENT["event, such as BIRT or MARR"] {
    DATE
    PLAC
    TYPE
  }
  class CITATION["SOUR (citation)"] {
    PAGE
    QUAY
  }
  class SOUR["SOUR (source)"] {
    TITL
    AUTH
    PUBL
  }
  class REPO["REPO (repository)"] {
    NAME
    ADDR
    WWW
  }

  HEAD --> "0..1" SUBM : SUBM
  FAM --> "0..2" INDI : HUSB, WIFE
  FAM --> "0..*" INDI : CHIL
  FAM --> "0..*" EVENT : contains
  INDI --> "0..*" EVENT : contains
  EVENT --> "0..*" CITATION : contains
  SOUR "1" <-- CITATION : points to
  REPO "0..*" <-- SOUR : REPO
```

The names are the short tags used in the file. The labels in brackets, and the words "contains" and "points to", are added here for clarity. `HUSB` and `WIFE` share one arrow, and a family can have at most one of each.

### Lines and records

A GEDCOM file is plain text. Each line starts with a level number and a tag, usually followed by a value. A line at level 2 adds detail to the nearest level 1 line above it, so `2 DATE 3 MAY 1899` under `1 BIRT` is the date of a birth. Level 0 starts a new record.

A record that others refer to has an identifier between at signs, such as `@I1@`. It only has meaning inside the file, and a program may assign new ones each time it exports.

The file opens with `HEAD`, where `GEDC` gives the GEDCOM version and `LANG` the default language. It can name a submitter (`SUBM`), who is the person or organisation that contributed the data. The last line is always `0 TRLR`.

### People and families

An `INDI` record is one person. A `NAME` is written as it is normally spoken, with slashes around the surname: `Rose /Sample/`. Someone who changed their name has several `NAME` lines, with the preferred one first. `SEX` is the sex at birth, with the values `M`, `F`, `X` for neither of those alone and `U` for undetermined.

People aren't linked to each other directly as parent and child. A `FAM` record joins them: `HUSB` and `WIFE` point to the partners, and each `CHIL` points to a child. Brothers and sisters are the people listed as children of the same family.

A `FAM` is a set of relationships, and says nothing about who lived in the same house. A person who married twice is a partner in two `FAM` records, and children of the two marriages share only one parent record. The partners may be unmarried, and either may be missing because nobody knows who they were.

`HUSB` and `WIFE` are historical names. The specification says not to infer a partner's sex or gender from them.

The links run both ways. A person has `FAMS` for each family in which they are a partner and `FAMC` for each one in which they are a child. Under `FAMC`, `PEDI` says what kind of child link it is, such as `BIRTH`, `ADOPTED` or `FOSTER`. An adopted child can therefore belong to two families.

### Events and attributes

An event happens on a date. `BIRT`, `DEAT`, `BURI` (burial) and `EMIG` (emigration) belong to a person, while `MARR` (marriage) and `DIV` (divorce) belong to a family. An attribute describes a person or family, often over a period, such as `OCCU` for an occupation or `RESI` for a residence. Both use the same details, including `DATE`, `PLAC` and the sources.

Old records are often vague, and dates can say so. `ABT 1872` means about 1872, and `BEF 1900` means 1900 or earlier. `BET 1895 AND 1898` means one unknown day within that range, while `FROM 1895 TO 1898` means the whole period. Dates are Gregorian unless the line names another calendar, such as `JULIAN`.

`PLAC` lists the parts of a place from the smallest to the largest, separated by commas.

A missing event only means that the file says nothing about it. `DEAT Y` states that a person has died, even with no date or place. `NO MARR` states that no marriage took place.

### Sources and how far to trust them

Family history depends on evidence, so GEDCOM separates a source from each use of it. The `SOUR` record describes a whole source, such as a parish register, with its title (`TITL`), author (`AUTH`) and publication details (`PUBL`). It can point to a `REPO`, the archive, library or person that holds it.

A citation is also tagged `SOUR`, but it sits under the fact that it supports. `PAGE` says where to look in the source, and `QUAY` rates the evidence:

- `0`: unreliable or estimated
- `1`: questionable, such as an interview or a census
- `2`: secondary, recorded officially some time after the event
- `3`: direct and primary

When two sources disagree about a birth, the person gets two `BIRT` structures, each with its own citation. The first is the preferred one, and the other evidence is kept.

### Example

This is a complete, very small file for a fictional family:

```gedcom
0 HEAD
1 GEDC
2 VERS 7.0
0 @I1@ INDI
1 NAME Ada /Example/
1 FAMS @F1@
0 @I2@ INDI
1 NAME Tom /Sample/
1 FAMS @F1@
0 @I3@ INDI
1 NAME Rose /Sample/
1 BIRT
2 DATE 3 MAY 1899
2 SOUR @S1@
3 PAGE Entry 214
3 QUAY 3
1 FAMC @F1@
0 @F1@ FAM
1 HUSB @I2@
1 WIFE @I1@
1 CHIL @I3@
1 MARR
2 DATE BET 1895 AND 1898
0 @S1@ SOUR
1 TITL Register of births, Harbour Town
0 TRLR
```

Family `F1` joins the partners Ada and Tom with their child Rose. Each of the three also points back to it. Rose's birth date comes from entry 214 of a register, which is described once in `S1` and rated as primary evidence. The marriage has no exact date, only a range, and no source yet.

### What is left out

The diagram omits the links from people back to families. It also simplifies citations, which can support a whole person, a family, a name or a note as well as an event. The [specification](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html) also describes:

- **All events and attributes:** there are separate lists for [individuals and families](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#events).
- **Media and notes:** [`OBJE` records](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#MULTIMEDIA_RECORD) describe photos and documents, and [`SNOTE` records](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#SHARED_NOTE_RECORD) hold notes used in several places.
- **Other relationships:** [`ASSO`](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#ASSOCIATION_STRUCTURE) links people who aren't in the same family, such as a godparent or a witness.
- **Dates:** the rules cover [each form of date](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#date) and [other calendars](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#A-calendars).
- **Religious ordinances:** there are structures for [Latter-day Saint ordinances](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#latter-day-saint-ordinances).
- **Extensions:** programs can add [their own tags](https://gedcom.io/specifications/FamilySearchGEDCOMv7.html#extensions), which start with an underscore.
