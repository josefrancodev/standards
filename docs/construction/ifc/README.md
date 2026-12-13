# IFC

Industry Foundation Classes is a data model for describing buildings and infrastructure, such as bridges, roads and railways. It covers the physical parts, their properties and how they fit together, so that different design and construction tools can share the same model.

- **Documentation:** [IFC 4.3 documentation](https://ifc43-docs.standards.buildingsmart.org/), with its [source on GitHub](https://github.com/buildingSMART/IFC4.3.x-development)
- **Publisher:** [buildingSMART International](https://www.buildingsmart.org/)
- **Version:** 4.3.2.0, also called IFC4X3_ADD2
- **License:** [CC BY-ND 4.0](https://github.com/buildingSMART/IFC4.x-development/blob/master/content/cover.md): free to use and share, but not to publish modified versions. No patent terms for implementers were found

## Purpose

Architects, engineers, contractors and owners often work in different software. IFC gives them a common, vendor-neutral description of a project, so a model made in one tool can be opened and used in another.

## When to use it

Use it to hand over a building model to another company, to combine models from several disciplines, or to archive a project in a format that doesn't depend on one product.

It is a large standard, and you decide which part of a model to share, so agree with the other party on what to include. It is meant for exchanging models between tools and doesn't replace the software used to design them.

## Context

buildingSMART says that [hundreds of applications](https://github.com/buildingSMART/technical.buildingsmart.org/blob/main/Industry-Foundation-Classes-%28IFC%29.md) can send and receive IFC data, including tools for design, simulation and viewing. The data can be stored in several formats, such as STEP, XML and JSON.

IFC is also an ISO standard. ISO sells it as [ISO 16739-1:2024](https://www.iso.org/standard/84123.html), while buildingSMART publishes its own version free of charge, with [the same structure and meaning](https://github.com/buildingSMART/IFC4.x-development/blob/master/content/cover.md).

## Data model

A drawing shows a wall as lines. IFC describes it as a wall: an object with a name, a type, properties and a place in the building. A model is made of three kinds of thing: the places a project is divided into, the physical elements in them, and the relationships that tie everything together.

```mermaid
classDiagram
  class IfcProject {
    Name
    LongName
    Phase
  }
  class IfcSite {
    Name
    RefLatitude
    RefLongitude
    RefElevation
  }
  class IfcBuilding {
    Name
    LongName
    CompositionType
  }
  class IfcBuildingStorey {
    Name
    LongName
    CompositionType
  }
  class IfcSpace {
    Name
    LongName
    PredefinedType
  }
  class IfcElement {
    <<abstract>>
    Name
    Tag
    ObjectPlacement
    Representation
  }
  class IfcElementType {
    <<abstract>>
    Name
    ElementType
  }
  class IfcPropertySet {
    Name
    Description
  }
  class IfcPropertySingleValue {
    Name
    NominalValue
    Unit
  }

  IfcProject "0..1" --> "0..*" IfcSite : IsDecomposedBy
  IfcSite "0..1" --> "0..*" IfcBuilding : IsDecomposedBy
  IfcBuilding "0..1" --> "0..*" IfcBuildingStorey : IsDecomposedBy
  IfcBuildingStorey "0..1" --> "0..*" IfcSpace : IsDecomposedBy
  IfcBuildingStorey "0..1" --> "0..*" IfcElement : ContainsElements
  IfcPropertySingleValue "1..*" <-- "0..*" IfcPropertySet : HasProperties
  IfcPropertySet "0..*" <-- "0..*" IfcElementType : HasPropertySets
  IfcElementType "0..1" <-- "0..*" IfcElement : IsTypedBy
  IfcPropertySet "0..*" <-- "0..*" IfcElement : IsDefinedBy
```

Everything in the diagram except `IfcPropertySingleValue` also has a `GlobalId`, a unique identifier that lets two versions of a model be compared. Most of the arrows are objects in their own right, as explained under [Relationships as objects](#relationships-as-objects). `HasPropertySets` and `HasProperties` are the exceptions, as they are plain fields.

### The spatial structure

An `IfcProject` is the root of the model, and a file has only one. It also sets the default units and the coordinate system. Below it is a tree of places. An `IfcSite` is the land, an `IfcBuilding` stands on it, an `IfcBuildingStorey` is a floor level, and an `IfcSpace` is a room or other area. For a space, `Name` is usually the room number on the plan and `LongName` is its full name, such as "Staff room".

A level can be split or grouped. `CompositionType` is `ELEMENT` for a normal building, `COMPLEX` for a group of buildings and `PARTIAL` for a section of one. Levels can also be skipped, so a small project can have a building and no site. Bridges, roads, railways and ports take the place of the building in infrastructure projects.

### Elements

An element is a physical part of the construction. `IfcElement` itself is abstract, so a file contains its subtypes, such as `IfcWall`, `IfcSlab`, `IfcDoor`, `IfcWindow`, `IfcPipeSegment` or `IfcFurniture`. `Tag` is the label on the part, such as "W-014".

Each element is contained in at most one place. A wall normally belongs to its storey. A lift shaft passes through every floor. It is contained in one of them, and the others only refer to it. A façade that covers several floors can belong to the building itself.

A room and its walls are different kinds of object. The room is an `IfcSpace`, an area that people use. The walls around it are elements. Floor area comes from the first, and quantities of brick from the second.

### Relationships as objects

To link two main objects, IFC usually creates a third one, with a name that starts with `IfcRel`. `IfcRelAggregates` connects a building to its storeys, and `IfcRelContainedInSpatialStructure` connects a storey to its walls. One such object can cover a hundred walls at once. The names on the arrows above, such as `IsDecomposedBy`, are how each side refers to the link.

A door isn't linked to its wall directly either. The wall has an opening, and the door fills the opening:

```mermaid
classDiagram
  direction LR
  class IfcWall
  class IfcRelVoidsElement
  class IfcOpeningElement
  class IfcRelFillsElement
  class IfcDoor

  IfcWall <-- IfcRelVoidsElement : RelatingBuildingElement
  IfcRelVoidsElement --> IfcOpeningElement : RelatedOpeningElement
  IfcOpeningElement <-- IfcRelFillsElement : RelatingOpeningElement
  IfcRelFillsElement --> IfcDoor : RelatedBuildingElement
```

If the door is removed, the hole is still there, as it would be on site.

### Types and occurrences

A school may have 60 identical doors. The shared description is stored once as a type, such as `IfcDoorType`, and each real door is an occurrence, an `IfcDoor` that refers to it. The type is like a page in a catalogue, and the occurrence is the door in room 12. `PredefinedType` narrows down the kind. For walls, the values include `SOLIDWALL`, `PARTITIONING` and `PARAPET`.

### Properties

An attribute such as `Name` is built into the schema. Most facts about a building are kept as properties, so that each country, trade or company can record its own. A property has a name and a value, and properties are grouped in an `IfcPropertySet`.

The standard defines many property sets, all with names that start with `Pset_`. `Pset_WallCommon`, for example, has `LoadBearing`, `IsExternal` and `FireRating`. A set that you invent must not use that prefix.

Sets can be attached to a type or to one occurrence. If both give the same property, the value on the occurrence wins. An office can say that all its brick walls have one fire rating, and then record the exception.

### Example

This is a wall on the ground floor of a fictional school, in the STEP format used for `.ifc` files. It is a fragment: the header of the file is left out, and so are the wall's shape and position. Each line is an object with a number, and `#4` refers to the object on line `#4`. A `$` is an empty attribute.

```step
#1=IFCPROJECT('2kn6XbDV18OezCsw0KSa8m',$,'New primary school',$,$,$,$,$,$);
#2=IFCSITE('0$opb5lCj8rvRDSQR_0QAY',$,'School grounds',$,$,$,$,$,.ELEMENT.,$,$,$,$,$);
#3=IFCBUILDING('2W16g4WljFwAQnbQA6HFZ5',$,'Main building',$,$,$,$,$,.ELEMENT.,$,$,$);
#4=IFCBUILDINGSTOREY('3O3v4Mozb3Gx7j7ZpsmfZ5',$,'Ground floor',$,$,$,$,$,.ELEMENT.,$);
#5=IFCWALL('2qzSfQBLjC5RWm0cq8HEyt',$,'Hall, north wall',$,$,$,$,'W-014',$);

#11=IFCRELAGGREGATES('3Sm9va8Z52wu6YCwfkyWBL',$,$,$,#1,(#2));
#12=IFCRELAGGREGATES('39siuFpwPFCwQ2L25xl_PT',$,$,$,#2,(#3));
#13=IFCRELAGGREGATES('0quS0ScxXCYf_lKDy6cxD4',$,$,$,#3,(#4));
#14=IFCRELCONTAINEDINSPATIALSTRUCTURE('2MKhSxT_jCHA81SEZ43N3o',$,$,$,(#5),#4);

#21=IFCPROPERTYSINGLEVALUE('LoadBearing',$,IFCBOOLEAN(.T.),$);
#22=IFCPROPERTYSET('0EEBpRtaTC2wUcG0frRDnU',$,'Pset_WallCommon',$,(#21));
#23=IFCWALLTYPE('3FCk7M_7f7kPiTCIldd$E6',$,'Brick wall, 300 mm',$,$,(#22),$,$,$,.SOLIDWALL.);
#24=IFCRELDEFINESBYTYPE('2buwFMc3z96R3ICjgTg4hM',$,$,$,(#5),#23);

#31=IFCPROPERTYSINGLEVALUE('IsExternal',$,IFCBOOLEAN(.T.),$);
#32=IFCPROPERTYSET('0W1VnHxmf4pfLTFGba588m',$,'Pset_WallCommon',$,(#31));
#33=IFCRELDEFINESBYPROPERTIES('1bVCfRTp5DnAz14Y$ptTPc',$,$,$,(#5),#32);
```

Objects 11 to 13 build the tree from project to storey, and object 14 places wall `#5` on the ground floor. The wall refers to a type, "Brick wall, 300 mm", through object 24. The type says that such walls are load-bearing. The wall has its own `Pset_WallCommon`, which adds that this one is external. A program that reads the wall combines the two sets, so the wall is both.

### What is left out

The tour follows one building and one element. A property can also hold a list, a range or a table, and places can have property sets too. The other areas are:

- **Shape and position:** each element can have a [placement](https://github.com/buildingSMART/IFC4.3.x-development/blob/master/docs/schemas/resource/IfcGeometricConstraintResource/README.md), often relative to its storey, and one or more [geometric representations](https://github.com/buildingSMART/IFC4.3.x-development/blob/master/docs/schemas/resource/IfcRepresentationResource/README.md).
- **[Materials](https://github.com/buildingSMART/IFC4.3.x-development/blob/master/docs/schemas/resource/IfcMaterialResource/README.md):** what an element is made of, including the layers of a wall.
- **[Building services](https://github.com/buildingSMART/IFC4.3.x-development/blob/master/docs/schemas/shared/IfcSharedBldgServiceElements/README.md):** pipes, ducts, cables and the systems they form.
- **[Structural analysis](https://github.com/buildingSMART/IFC4.3.x-development/blob/master/docs/schemas/domain/IfcStructuralAnalysisDomain/README.md):** the engineer's model of loads and supports.
- **[Schedules](https://github.com/buildingSMART/IFC4.3.x-development/blob/master/docs/schemas/core/IfcProcessExtension/README.md) and [costs](https://github.com/buildingSMART/IFC4.3.x-development/blob/master/docs/schemas/shared/IfcSharedMgmtElements/README.md):** construction tasks and cost items.
- **Infrastructure:** [roads](https://github.com/buildingSMART/IFC4.3.x-development/blob/master/docs/schemas/domain/IfcRoadDomain/README.md), [railways](https://github.com/buildingSMART/IFC4.3.x-development/blob/master/docs/schemas/domain/IfcRailDomain/README.md) and [ports and waterways](https://github.com/buildingSMART/IFC4.3.x-development/blob/master/docs/schemas/domain/IfcPortsAndWaterwaysDomain/README.md).
