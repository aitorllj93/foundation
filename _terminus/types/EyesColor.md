---
kind: mdbase.type
name: EyesColor
version: 1
description: An eyes color.
collection:
  display:
    name_field: name
    description_field: description
    icon: lucide:eye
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
      iso197945Code:
        description: Decimal value in biometric face image standard.
        type: integer
        minimum: 0
        maximum: 255
      lpcrCode:
        description: Closest matching code in LPCR (Liberated Pixel Cup Revised) palette
        type: string
        enum:
          - black
          - blue
          - brown
          - gray
          - green
          - hazel
          - purple
      inColorPalette:
        description: A ColorPalette that contains this color.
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
      ulpcCode:
        description: Closest matching code in ULPC (Universal Liberated Pixel Cup) palette
        type: string
        enum:
          - blue
          - green
          - purple
          - red
          - orange
          - yellow
          - brown
          - gray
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
      name: Eyes Color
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
                scope: "#/properties/ulpcCode"
                options:
                  format: lpcr:palette:eye:ulpc
                label: ULPC
              - type: Control
                scope: "#/properties/lpcrCode"
                options:
                  format: lpcr:palette:eye:lpcr
                label: LPCR
              - type: Control
                scope: "#/properties/iso197945Code"
                label: ISO 19794-5
          - type: HorizontalLayout
            elements:
              - type: Control
                scope: "#/properties/value"
                label: Color
                options:
                  format: color
              - type: Control
                scope: "#/properties/valueFormat"
                label: Format
          - type: Control
            scope: "#/properties/valueRamp"
            options:
              format: color
---

Thing > Intangible > Color > EyesColor

An eyes color.
