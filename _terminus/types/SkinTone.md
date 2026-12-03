---
kind: mdbase.type
name: SkinTone
version: 1
description: A skin tone.
collection:
  display:
    icon: "reicon:body-duotone"
  "x-terminus":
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
            items: { type: string }
      alternateName:
        description: An alias for the item.
        type: array
        items:
          type: string
      description:
        description: A description of the item.
        type: string
      fitzpatrickCode:
        description: Closest matching code in Fitzpatrick Scale
        type: integer
        minimum: 1
        maximum: 6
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
      lpcrCode:
        description: Closest matching code in LPCR (Liberated Pixel Cup Revised) palette
        type: string
        enum:
          - ivory
          - porcelain
          - peach
          - tan
          - tawny
          - honey
          - bronze
          - brown
          - coffee
      mstCode:
        description: Closest matching code in Monk Skin Tone Scale
        type: integer
        minimum: 1
        maximum: 10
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
      ulpcCode:
        description: Closest matching code in ULPC (Universal Liberated Pixel Cup) palette
        type: string
        enum:
          - light
          - amber
          - olive
          - taupe
          - bronze
          - brown
          - black
          - blue
          - bright_green
          - dark_green
          - fur_black
          - fur_brown
          - fur_copper
          - fur_gold
          - fur_grey
          - fur_tan
          - fur_white
          - green
          - lavender
          - pale_green
          - zombie
          - zombie_green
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
      name: Skin Tone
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
                scope: "#/properties/mstCode"
                label: Monk Skin Tone
              - type: Control
                scope: "#/properties/fitzpatrickCode"
                label: Fitzpatrick Scale
          - type: HorizontalLayout
            elements:
              - type: Control
                scope: "#/properties/ulpcCode"
                label: ULPC
                options:
                  format: lpcr:palette:body:ulpc
              - type: Control
                scope: "#/properties/lpcrCode"
                label: LPCR
                options:
                  format: lpcr:palette:body:lpcr
---

Thing > Intangible > Color > SkinTone

A skin tone.
