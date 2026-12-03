---
kind: mdbase.type
name: AnnotationSet
version: 1
description: A set of annotations.
collection:
  display:
    icon: "iconoven:syntax-highlight"
    name_field: title
  "x-terminus":
    accent: mauve
    categories: ["papers"]
schema:
  dialect: json-schema-2020-12
  value:
    type: object
    additionalProperties: true
    properties:
      "@id":
        description: The identity of the annotation set. A uuid formatted as a URN is recommended.
        type: string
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
      identifier:
        description: The identifier property represents any kind of identifier for any
          kind of Thing, such as ISBNs, GTIN codes, UUIDs etc. Schema.org provides dedicated
          properties for representing many of these, either as textual strings or as URL
          (URI) links. See background notes for more details.
        type: array
        items:
          type: string
      generated:
        description: The time when the set was generated.
        type: string
      generator:
        description: The agent responsible for the generation of the object serialisation.
        type: object
        properties:
          "@type":
            description: "The RDF structure type. It MUST be “Software”."
            type: string
            const: "Software"
          id:
            description: The identity of the generator software. The recommended value is the GitHub URL of the application source code.
            type: string
          name:
            description: The name of the generator software.
            type: string
          homepage:
            description: The home page presenting the generator software.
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
      title:
        description: A title helping on the identification of the set.
        type: string
      url:
        description: URL of the item.
        type: string
    required:
      - "@type"
x-terminus-form:
  properties:
    file.name:
      displayName: Name
  views:
    - type: table
      name: Annotations
      accent: mauve
      icon: "reicon:text-highlight"
      rowIcon: "reicon:text-highlight"
      filters:
        and:
          - 'inAnnotationSet == this.file.name'
      order:
      - file.name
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
            scope: "#/properties/generator"
          - type: Control
            scope: "#/properties/url"
          - type: Control
            scope: "#/properties/about"
---

Thing > CreativeWork > AnnotationSet

A set of annotations.

An annotation with a Body structure corresponds to a "comment". An annotation without Body structure corresponds to a "highlight" if its Selector defines a range of characters, a space in an image or a time period, and a "bookmark" if it does not.

