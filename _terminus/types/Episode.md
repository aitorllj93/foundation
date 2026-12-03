---
kind: mdbase.type
name: Episode
version: 1
description: A media episode (e.g. TV, radio, video game) which can be part of a series or season.
collection:
  display:
    icon: "lucide:numbers"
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
            items: { type: string }
      about:
        description: The subject matter of an object.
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
      episodeNumber:
        description: Position of the episode within an ordered group of episodes.
        type: number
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
      partOfSeason:
        description: The season to which this episode belongs.
        type: string
      partOfSeries:
        description: The series to which this episode or season belongs. Supersedes partOfTVSeries.
        type: string
      url:
        description: URL of the item.
        type: string
    required:
      - "@type"
x-terminus-form:
  views:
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
                scope: "#/properties/episodeNumber"
          - type: HorizontalLayout
            elements:
              - type: Control
                scope: "#/properties/partOfSeries"
              - type: Control
                scope: "#/properties/partOfSeason"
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

Thing > CreativeWork > Episode

A media episode (e.g. TV, radio, video game) which can be part of a series or season.
