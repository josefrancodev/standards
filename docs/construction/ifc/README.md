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

A model has one project, which is broken down into sites, buildings and storeys. Physical elements, such as walls and doors, are placed in that structure. Further details are attached as property sets, which are named groups of properties. Everything in the diagram except `IfcPropertySingleValue` also has a `GlobalId`, a unique identifier.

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
    ElevationOfRefHeight
    ElevationOfTerrain
  }
  class IfcBuildingStorey {
    Name
    LongName
    Elevation
  }
  class IfcElement {
    Name
    ObjectType
    Tag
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
  IfcBuildingStorey "0..1" --> "0..*" IfcElement : ContainsElements
  IfcPropertySet "0..*" <-- "0..*" IfcElement : IsDefinedBy
  IfcPropertySingleValue "1..*" <-- "0..*" IfcPropertySet : HasProperties
```

In IFC, most of these links are objects in their own right, such as `IfcRelAggregates` and `IfcRelContainedInSpatialStructure`. The diagram draws them as plain arrows.

It shows only one common breakdown. Bridges, roads and railways can take the place of the building, and an element can be placed directly in a site or building. Sites, buildings and storeys can have property sets too, and a property can hold more than a single value. Shapes, materials, types, costs and schedules are left out.
