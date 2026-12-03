---
kind: mdbase.type
name: SizeSpecification
version: 1
description: Size related properties of a product, typically a size code (name) and optionally a sizeSystem, sizeGroup, and product measurements (hasMeasurement). In addition, the intended audience can be defined through suggestedAge, suggestedGender, and suggested body measurements (suggestedMeasurement).
collection:
  display:
    icon: "iconaut:tape-measure"
  "x-terminus":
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
            items: { type: string }
      hasMeasurement:
        description: A measurement of an item, For example, the inseam of pants, the wheel size of a bicycle, the gauge of a screw, or the carbon footprint measured for certification by an authority. Usually an exact measurement, but can also be a range of measurements for adjustable products, for example belts and ski bindings.
        type: array
        items:
          type: object
          description: A point value or interval for product characteristics and other purposes.
          properties:
            "@type":
              type: string
              const: QuantitativeValue
            maxValue:
              type: number
              description: The upper value of some characteristic or property.
            minValue:
              type: number
              description: The lower value of some characteristic or property.
            unitCode:
              type: string
              description: "The unit of measurement given using the UN/CEFACT Common Code (3 characters) or a URL. Other codes than the UN/CEFACT Common Code may be used with a prefix followed by a colon."
            unitText:
              type: string
              description: A string or text indicating the unit of measurement. Useful if you cannot provide a standard unit code for unitCode.
            value:
              type: string
              description: "The value of a QuantitativeValue (including Observation) or property value node."
            valueReference:
              type: string
              description: "A secondary value that provides additional information on the original value, e.g. a reference temperature or a type of measurement."
      name:
        description: The name of the item.
        anyOf:
          - type: array
            items:
              type: string
          - type: string
      sizeGroup:
        description: The size group (also known as "size type") for a product's size.
          Size groups are common in the fashion industry to define size
          segments and suggested audiences for wearable products.
          Multiple values can be combined, for example "men's big and
          tall", "petite maternity" or "regular".
        type: string
      sizeSystem:
        description: The size system used to identify a product's size. Typically either
          a standard (for example, "GS1" or "ISO-EN13402"), country code
          (for example "US" or "JP"), or a measuring system (for example
          "Metric" or "Imperial").
        type: string
      suggestedAge:
        description: The age or age range for the intended audience or person, for example 3-12 months for infants, 1-5 years for toddlers.
        type: string
      suggestedGender:
        description: The suggested gender of the intended person or audience, for example "male", "female", or "unisex".
        type: string
      suggestedMeasurement:
        description: A suggested range of body measurements for the intended audience or person, for example inseam between 32 and 34 inches or height between 170 and 190 cm. Typically found on a size chart for wearable products.
        type: string
    required:
      - "@type"
---
A Schema.org Enumeration Type

Thing > Intangible > Enumeration > QualitativeValue > SizeSpecification

Size related properties of a product, typically a size code (name) and optionally a sizeSystem, sizeGroup, and product measurements (hasMeasurement). In addition, the intended audience can be defined through suggestedAge, suggestedGender, and suggested body measurements (suggestedMeasurement).
