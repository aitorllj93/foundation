---
kind: mdbase.type
name: Taxon
version: 1
description: A set of organisms asserted to represent a natural cohesive biological unit.
collection:
  display:
    icon: "streamline-cyber:gorilla"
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
      childTaxon:
        description: "Closest child taxa of the taxon in question. Inverse property: parentTaxon."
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
      image:
        type: array
        items:
          type: string
      name:
        description: The name of the item.
        type: string
      parentTaxon:
        description: "Closest parent taxon of the taxon in question. Inverse property: childTaxon"
        type: string
      sameAs:
        description: URL of a reference Web page that unambiguously indicates the item's
          identity. E.g. the URL of the item's Wikipedia page, Wikidata entry, or official
          website.
        type: array
        items:
          type: string
      taxonRank:
        description: "The taxonomic rank of this taxon given preferably as a URI from a controlled vocabulary – typically the ranks from TDWG TaxonRank ontology or equivalent Wikidata URIs."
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
    termCode:
      displayName: Code
    description:
      displayName: Description
  views:
    - type: form
      name: Taxon
      layout:
        type: VerticalLayout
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
                scope: "#/properties/parentTaxon"
              - type: Control
                scope: "#/properties/taxonRank"
          - type: Control
            scope: "#/properties/sameAs"
    - type: table
      name: Descendants
      accent: rose
      icon: "streamline-cyber:gorilla"
      rowIcon: "streamline-cyber:gorilla"
      filters:
        and:
          - 'parentTaxon == this.file.name'
      order:
      - file.name
      - termCode
      - description
---
A Schema.org Type

Thing > Taxon

A set of organisms asserted to represent a natural cohesive biological unit.
