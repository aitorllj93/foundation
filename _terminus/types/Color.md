---
kind: mdbase.type
name: Color
version: 1
description: A color.
collection:
  display:
    icon: "lucide:paintbrush"
  "x-terminus":
    accent: mauve
    categories: ["core"]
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
      alternateName:
        description: An alias for the item.
        type: array
        items:
          type: string
      description:
        description: A description of the item.
        type: string
      identifier:
        description: The identifier property represents any kind of identifier for any
          kind of Thing, such as ISBNs, GTIN codes, UUIDs etc. Schema.org provides dedicated
          properties for representing many of these, either as textual strings or as URL
          (URI) links. See background notes for more details.
        type: array
        items:
          type: string
      inColorPalette:
        description: A ColorPalette that contains this color.
        type: array
        items:
          type: string
      name:
        description: The name of the item.
        type: string
      sameAs:
        description: URL of a reference Web page that unambiguously indicates the item's
          identity. E.g. the URL of the item's Wikipedia page, Wikidata entry, or official
          website.
        type: array
        items:
          type: string
      url:
        description: URL of the item.
        type: string
      value:
        description: The actual color. Can be in any CSS valid format ( rgb, hex, oklab...).
        type: string
      valueFormat:
        description: The format of the color. Can be any CSS valid format ( rgb, hex, oklab...).
        type: string
        enum:
          - RGBHex
          - RGB
          - HSL
          - HWB
          - Lab
          - LCH
          - Oklab
          - OkLCh
      valueRamp:
        description: Ordered values of the color ramp, from darkest to lightest. Uses the same valueFormat as value.
        type: array
        items:
          type: string
    required:
      - "@type"
x-terminus-form:
  views:
    - type: form
      name: Color
      layout:
        type: Group
        elements:
          - type: HorizontalLayout
            elements:
              - type: Control
                scope: "#/properties/name"
              - type: Control
                scope: "#/properties/inColorPalette"
          - type: Control
            scope: "#/properties/description"
            options:
              multi: true
          - type: HorizontalLayout
            elements:
              - type: Control
                scope: "#/properties/value"
                options: 
                  format: color
              - type: Control
                scope: "#/properties/valueFormat"
          - type: Control
            scope: "#/properties/valueRamp"
---
A Schema.org Type

Thing > Intangible > Color

A color.
