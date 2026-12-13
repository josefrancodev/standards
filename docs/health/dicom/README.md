# DICOM

Digital Imaging and Communications in Medicine is the standard for medical images, such as X-rays, CT scans and ultrasound. It covers both the files and the way machines exchange them.

- **Documentation:** [current edition](https://www.dicomstandard.org/current), in 20 parts
- **Publisher:** DICOM Standards Committee, through the [National Electrical Manufacturers Association](https://www.nema.org/) (NEMA)
- **Version:** 2026e. A new edition comes out several times a year
- **License:** copyright NEMA, and free to read. Its [patent page](https://www.dicomstandard.org/patent) says that no licence is needed to implement it. See the note on patents below

## Purpose

A hospital has scanners, screens and archives from many suppliers. DICOM lets them work together, so a scan from one machine can be stored by a second and viewed on a third. It also keeps each image together with the facts that make it useful, such as who the patient is and how large one pixel is in real life.

## When to use it

Use it whenever you store, send or display medical images, or build software that reads them. Research on medical images usually starts from DICOM files too.

It isn't meant for the rest of the medical record. For diagnoses, test results and prescriptions, use [FHIR](../fhir/README.md). DICOM files also contain personal health data, so don't share them before that data has been removed.

**Patents:** DICOM has a patent policy, under which members must disclose patents that they know are needed. This page couldn't confirm what licence terms they then have to offer, or whether the disclosures are public. Ask the [DICOM Secretariat](https://www.dicomstandard.org/patent) if this matters to you.

## Context

DICOM is used in almost every device for radiology, heart imaging and radiotherapy, and increasingly in fields such as eye care and dentistry. The archive in a hospital is usually called a PACS, for "picture archiving and communication system".

FHIR and DICOM complement each other. A FHIR [`ImagingStudy`](https://hl7.org/fhir/R5/imagingstudy.html) says that a scan exists and where to find it, while the images stay in DICOM.

## Data model

DICOM arranges images the way a hospital works. A patient is examined, the examination produces groups of images, and each group comes from one machine.

```mermaid
classDiagram
  class Patient {
    PatientName
    PatientID
    PatientBirthDate
  }
  class Study {
    StudyInstanceUID
    StudyDate
    StudyDescription
    AccessionNumber
  }
  class Series {
    SeriesInstanceUID
    Modality
    SeriesDescription
  }
  class Equipment {
    Manufacturer
    InstitutionName
  }
  class Instance["SOP Instance"] {
    SOPInstanceUID
    SOPClassUID
    InstanceNumber
    Rows
    Columns
    PixelData
  }

  Patient "1" --> "1..*" Study : is examined in
  Study "1" --> "1..*" Series : consists of
  Series "1" --> "1..*" Instance : contains
  Equipment "1" --> "1..*" Series : produced
```

The fields are the standard's own keywords, and the relation labels are descriptions. DICOM calls the levels information entities.

### Study, series and instance

Alice has a cough that won't go away, and her doctor orders a chest scan. That examination is the study. `AccessionNumber` links it to the order.

The machine makes two sets of images, one with thick slices and one with thin ones. Each is a series. All the images in a series come from the same machine and the same kind of device. `Modality` gives that kind as a short code: `CT` for a CT scan, `MR` for magnetic resonance, `US` for ultrasound.

Each image is an instance. The standard's name for it, SOP Instance, is short for "service-object pair". An instance is often one slice, so one scan can have hundreds. Not every instance is an image: reports and heart traces can be instances too.

### Tags

Everything in a DICOM file except the opening bytes is a list of data elements. Each has a tag, which is a pair of numbers such as `(0010,0010)` for the patient's name. Software looks for the tag, so the name of the field can be shown in any language.

Each element also has a two-letter code for its type, called the value representation. `DA` is a date and `PN` a person's name. Makers can add their own elements, with an odd first number, and other software may not understand those.

### Identifiers

Studies, series and instances each have a UID, a long number with dots that is unique in the world. Two hospitals can therefore exchange scans without confusing them. Don't read any meaning into the digits.

Patients don't have one. `PatientID` is only unique within the hospital that gave it. This is why combining scans from two hospitals is hard, even though the scans themselves have good identifiers.

`SOPClassUID` is different. It says what kind of object this is, such as a CT image, and the standard defines the values.

### Why each image repeats everything

An image file contains the patient, study and series details as well as the picture. With hundreds of slices, the name is stored hundreds of times. This looks wasteful, but it means that one file makes sense by itself, and a picture can't be separated from the person it belongs to.

There is a price. If a name was misspelt, every file has to be corrected. And an image can't be shared for teaching or research until the personal details are removed from all the places where they appear. The standard has [a list of those places](https://dicom.nema.org/medical/dicom/current/output/chtml/part15/chapter_E.html), but warns that following it isn't a guarantee. A name can also be part of the picture itself.

### Example

DICOM files aren't text, but the standard also defines a JSON form for use on the web. This is part of one slice from Alice's scan, without the pixels:

```json
{
  "00080016": { "vr": "UI", "Value": ["1.2.840.10008.5.1.4.1.1.2"] },
  "00080018": { "vr": "UI", "Value": ["2.25.112002271355522253564785732099539010834"] },
  "00080020": { "vr": "DA", "Value": ["20261214"] },
  "00080060": { "vr": "CS", "Value": ["CT"] },
  "00081030": { "vr": "LO", "Value": ["Chest scan"] },
  "0008103E": { "vr": "LO", "Value": ["Lungs, thin slices"] },
  "00100010": { "vr": "PN", "Value": [{"Alphabetic": "Example^Alice"}] },
  "00100020": { "vr": "LO", "Value": ["H-20417"] },
  "0020000D": { "vr": "UI", "Value": ["2.25.227614486281181407557442018802287424071"] },
  "0020000E": { "vr": "UI", "Value": ["2.25.235730604437435455300573805206647727570"] },
  "00200013": { "vr": "IS", "Value": [42] },
  "00280010": { "vr": "US", "Value": [512] },
  "00280011": { "vr": "US", "Value": [512] }
}
```

The first entry says that this is a CT image. The scan took place on 14 December 2026 (`00080020`), and the modality is `CT` (`00080060`). `00100010` is the name, with `^` between the family name and the given name. The three long numbers are the UIDs of the instance, study and series. All the slices in this series share the last two. This one is number 42 (`00200013`), and is 512 pixels high and wide.

A real file has many more elements, including the spacing between pixels, without which nobody could measure anything in the image.

### What is left out

DICOM has [20 parts](https://www.dicomstandard.org/current). Other areas include:

- **Many more kinds of object:** structured reports, radiotherapy plans and microscope slides, among others.
- **[Worklists](https://dicom.nema.org/medical/dicom/current/output/chtml/part04/chapter_K.html):** how a scanner finds out which patient comes next, so that nobody has to type the name.
- **[How grey values are shown](https://dicom.nema.org/medical/dicom/current/output/chtml/part14/PS3.14.html):** so that an image looks the same on every screen.
- **Conformance statements:** documents in which a supplier lists exactly which parts a product supports.

## Message flow

When Alice's scan is finished, the scanner sends it to the hospital's archive. The two first agree on what they can exchange. DICOM calls this agreement an association.

```mermaid
sequenceDiagram
  participant S as CT scanner
  participant A as Archive
  S->>A: A-ASSOCIATE request (CT images, possible encodings)
  A-->>S: A-ASSOCIATE accept (chosen encoding)
  loop for each slice
    S->>A: C-STORE request (one SOP Instance)
    A-->>S: C-STORE response (0000, success)
  end
  S->>A: A-RELEASE request
  A-->>S: A-RELEASE response
```

The standard fixes these messages and their order. When the scanner sends the images is up to the hospital. It may do so after each slice or at the end.

### Agreeing first

Images can be stored in many ways, compressed or not, and not every system can read them all. In its first message, the scanner lists the kinds of object it wants to send and the encodings it can use for each. The archive picks an encoding or turns a kind down. A problem therefore shows up before any image is sent.

### When something goes wrong

Every image gets its own answer. A code other than `0000` can be a warning or a failure, such as an archive that is full. The scanner then knows which images are missing and can send those again. As each instance has a UID, the archive can tell that it already has one.

Success only means that the image has arrived. Before the scanner deletes its own copy, it can ask for storage commitment, in which the archive confirms that it will keep the images safe.

### Finding and viewing

To look at the scan, the doctor's workstation searches the archive with `C-FIND`, for example by patient or date. It then asks for the images with `C-MOVE` or `C-GET`. With `C-MOVE`, the archive opens a new association and sends them with `C-STORE`, as the scanner did.

Newer systems often use [DICOMweb](https://www.dicomstandard.org/using/dicomweb), which does the same over [HTTP](../../web/http/README.md). It has a request each for storing (STOW-RS), searching (QIDO-RS) and fetching (WADO-RS).

The flow leaves out [storage commitment](https://dicom.nema.org/medical/dicom/current/output/chtml/part04/chapter_J.html) and [all the status codes](https://dicom.nema.org/medical/dicom/current/output/chtml/part04/sect_B.2.3.html).
