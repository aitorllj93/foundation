---
kind: mdbase.type
name: HairColor
version: 1
description: a hair color.
collection:
  display:
    name_field: name
    description_field: description
    icon: mingcute:hair-2-fill
    color_field: value
  x-terminus:
    accent: rose
    categories: ["biology"]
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
      inColorPalette:
        description: A ColorPalette that contains this color.
        type: array
        items:
          type: string
      iso197945Code:
        description: Decimal value in biometric face image standard.
        type: integer
        minimum: 0
        maximum: 255
      lpcrCode:
        description: Closest matching code in LPCR (Liberated Pixel Cup Revised) palette
        type: string
        enum:
          - ash_brown
          - black
          - blonde
          - blue
          - brown
          - charcoal
          - chestnut
          - gray
          - green
          - orange
          - pink
          - platinum
          - purple
          - raven
          - red
          - ruby
          - silver
          - teal
          - violet
          - white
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
        enum:
          - ash
          - black
          - blonde
          - blue
          - carrot
          - chestnut
          - dark_brown
          - dark_gray
          - ginger
          - gold
          - gray
          - green
          - light_brown
          - navy
          - orange
          - pink 
          - platinum
          - purple
          - raven
          - red
          - redhead
          - rose
          - sandy
          - strawberry
          - violet
          - white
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
      name: Hair Color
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
          - type: HorizontalLayout
            elements:
              - type: Control
                scope: "#/properties/ulpcCode"
                options:
                  format: lpcr:palette:hair:ulpc
                label: ULPC
              - type: Control
                scope: "#/properties/lpcrCode"
                options:
                  format: lpcr:palette:hair:lpcr
                label: LPCR
              - type: Control
                scope: "#/properties/iso197945Code"
                label: ISO 19794-5
---

Thing > Intangible > Color > HairColor

A hair color.
