---
kind: mdbase.type
name: HairStyle
version: 1
description: A hair style.
collection:
  display:
    name_field: name
    description_field: description
    icon: mingcute:hair-2-line
    color_field: value
  x-terminus:
    accent: teal
    categories: ["products"]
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
      lpcrCode:
        description: Closest matching code in LPCR (Liberated Pixel Cup Revised) palette
        type: string
      name:
        description: The name of the item.
        type: string
      sameAs:
        description: URL of a reference Web page that unambiguously indicates the item's identity. E.g. the URL of the item's Wikipedia page, Wikidata entry, or official website.
        type: array
        items:
          type: string
      ulpcCode:
        description: Closest matching code in ULPC (Universal Liberated Pixel Cup) palette
        type: string
      url:
        description: URL of the item.
        type: string
    required:
      - "@type"
x-terminus-form:
  views:
    - type: form
      name: Hair Style
      layout:
        type: Group
        elements:
          - type: HorizontalLayout
            elements:
              - type: Control
                scope: "#/properties/name"
              - type: Control
                scope: "#/properties/lpcrCode"
                label: LPCR
          - type: Control
            scope: "#/properties/description"
            options:
              multi: true
---

Thing > Intangible > Color > HairStyle

A hair style.
