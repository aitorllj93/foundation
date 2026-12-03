---
kind: mdbase.type
name: Month
version: 1
description: A month within a Calendar.
collection:
  display:
    icon: "calendar-days"
  "x-terminus":
    accent: indigo
    categories: ["events"]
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
      additionalType:
        description: An additional type for the item, typically used for adding more specific types from external vocabularies in microdata syntax. This is a relationship between something and a class that the thing is in. Typically the value is a URI-identified RDF class, and in this case corresponds to the use of rdf:type in RDF. Text values can be used sparingly, for cases where useful information can be added without their being an appropriate schema to reference. In the case of text values, the class label should follow the schema.org style guide.
        type: array
        items:
          type: string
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
      anchor:
        description: A named day of the month from which other days are reckoned, such as the Kalends, Nones, or Ides.
        type: array
        items:
          title: DayAnchor
          description: A named reference day within a month of a Calendar.
          type: object
          properties:
            name:
              description: The name of the item.
              type: string
            dayOfMonth:
              description: The ordinal day of the month on which the anchor falls.
              type: integer
      certainty:
        description: The degree of evidential support for the rule described by this item.
        oneOf:
          - const: Attested
            title: Attested
            description: Directly supported by primary sources.
          - const: Reconstructed
            title: Reconstructed
            description: Inferred from indirect evidence, with broad scholarly agreement.
          - const: Conjectural
            title: Conjectural
            description: Hypothesized or disputed.
      citation:
        description: A reference to a source supporting this item, e.g. "Ovid, Fasti 2.267".
        type: array
        items:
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
        description: An image of the item. This can be a URL or a fully described ImageObject.
        type: array
        items:
          type: string
      inLanguage:
        description: The language of the content or performance or used in an action. Please use one of the language codes from the IETF BCP 47 standard. See also availableLanguage. Supersedes language.
        type: string
      isBasedOn:
        description: The month from which this one derives.
        type: array
        items:
          type: string
      name:
        description: The name of the item.
        type: string
      numberOfDays:
        description: The number of days in the month in a common year.
        type: string
      partOfCalendar:
        description: The calendar this month belongs to.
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
    required:
      - "@type"
---
Thing > Intangible > Month


A month within a Calendar.