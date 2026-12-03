---
kind: mdbase.type
name: VideoGameSeries
version: 1
description: A video game series.
collection:
  display:
    icon: gamepad
  "x-terminus":
    accent: purple
    categories: ["creative-works"]
schema:
  dialect: json-schema-2020-12
  value:
    type: object
    additionalProperties: true
    properties:
      "@type":
        anyOf:
          - type: string
          - type: array
            items:
              type: string
      about:
        description: The subject matter of an object.
        type: array
        items:
          type: string
      additionalType:
        description: An additional type for the item, typically used for adding more specific types from external vocabularies in microdata syntax. This is a relationship between something and a class that the thing is in. Typically the value is a URI-identified RDF class, and in this case corresponds to the use of rdf:type in RDF. Text values can be used sparingly, for cases where useful information can be added without their being an appropriate schema to reference. In the case of text values, the class label should follow the schema.org style guide.
        type: array
        items:
          type: string
      alternateName:
        description: An alias for the item.
        type: array
        items:
          type: string
      description:
        description: A description of the item.
        type: string
      identifier:
        description: The identifier property represents any kind of identifier for any kind of Thing, such as ISBNs, GTIN codes, UUIDs etc. Schema.org provides dedicated properties for representing many of these, either as textual strings or as URL (URI) links. See background notes for more details.
        type: array
        items:
          type: string
      name:
        description: The name of the item.
        type: string
      sameAs:
        description: URL of a reference Web page that unambiguously indicates the item's identity. E.g. the URL of the item's Wikipedia page, Wikidata entry, or official website.
        type: array
        items:
          type: string
      url:
        description: URL of the item.
        type: string
      version:
        description: The version of the CreativeWork embodied by a specified resource.
        type: string
    required:
      - "@type"
x-terminus-form:
  properties:
    file.name:
      displayName: Name
    episodeNumber:
      displayName: Episode
    termCode:
      displayName: Code
    alternateName:
      displayName: Known as
  views:
    - type: table
      name: Episodes
      accent: mauve
      icon: "lucide:numbers"
      rowIcon: "joystick"
      filters:
        and:
          - 'partOfSeries == this.file.name'
      order:
      - file.name
      - episodeNumber
      - termCode
      - alternateName
    - type: form
      name: Properties
      layout:
        type: Group
        elements:
          - type: HorizontalLayout
            elements:
              - type: Control
                scope: "#/properties/name"
              - type: Control
                scope: "#/properties/alternateName"
          - type: Control
            scope: "#/properties/description"
            options:
              multi: true
          - type: HorizontalLayout
            elements:
              - type: Control
                scope: "#/properties/identifier"
              - type: Control
                scope: "#/properties/sameAs"
          - type: Control
            scope: "#/properties/url"
          - type: Control
            scope: "#/properties/about"
---
A Schema.org Type

Thing > CreativeWork > CreativeWorkSeries > VideoGameSeries
Thing > Intangible > Series > CreativeWorkSeries > VideoGameSeries

A video game series.
