---
kind: mdbase.type
name: Annotation
version: 1
description: User annotations convey textual information about a resource segment in a publication.
collection:
  display:
    icon: "reicon:text-highlight"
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
        description: The identity of the annotation. A uuid formatted as a URN is recommended.
        type: string
      "@type":
        anyOf:
          - type: string
          - type: array
            items: { type: string }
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
      body:
        description: The annotation body.
        type: object
        properties:
          "@type":
            description: "The body type. It MUST be “TextualBody”."
            type: string
            const: "TextualBody"
          value:
            description: The textual content of the annotation.
            type: string
          format:
            description: "The media-type of the annotation value; 'text/plain' by default; 'text/markdown' is recommended."
            type: string
          color:
            description: "The colour of the annotation; yellow by default."
            type: string
            enum:
              - "pink" 
              - "orange" 
              - "yellow" 
              - "green" 
              - "blue" 
              - "purple"
          highlight:
            description: "The style of the annotation; solid background by default."
            type: string
            enum:
              - "solid" 
              - "underline"
              - "strikethrough"
              - "outline"	
          language:
            description: The language of the annotation.
            type: string
          textDirection:
            description: "The direction of the text; left-to-right by default."
            type: string
            enum: ["ltr", "rtl"]
          tags:
            description: Free text categorising the annotation.
            type: array
            items:
              type: string
      created:
        description: The time when the annotation was created.
        type: string
      creator:
        description: The creator of the annotation. This may be either a human or an organization.
        type: string
      description:
        description: A description of the item.
        type: string
      disambiguatingDescription:
        description: A sub property of description. A short description of the item used to disambiguate from other, similar items. Information from other properties (in particular, name) may be necessary for the description to be useful for disambiguation.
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
        anyOf:
          - type: string
          - type: array
            items: { type: string }
      inAnnotationSet:
        description: An AnnotationSet that contains this annotation.
        type: string
      keywords:
        description: Keywords or tags used to describe some item. Multiple textual entries in a keywords list are typically delimited by commas, or by repeating the property.
        type: array
        items:
          type: string
      modified:
        description: The time the annotation was modified after creation.
        type: string
      motivation:
        description: The motivation for the annotation's creation.
        type: string
        enum:
          - "bookmarking"
          - "hightlighting"
          - "commenting"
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
      target:
        description: The target content of the annotation.
        anyOf:
          - type: string
          - type: object
            properties:
              source:
                description: The identity of the target resource.
                type: string
              selector:
                description: The segment of the target resource that is annotated.
                type: array
                items:
                  type: object
              meta:
                description: Indications that help locate the selector in the resource.
                type: object
      url:
        description: URL of the item.
        type: string
    required:
      - "@type"
---

Thing > Annotation

User annotations convey textual information about a resource segment in a publication.

An annotation with a Body structure corresponds to a "comment". An annotation without Body structure corresponds to a "highlight" if its Selector defines a range of characters, a space in an image or a time period, and a "bookmark" if it does not.

