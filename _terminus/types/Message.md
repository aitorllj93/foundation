---
kind: mdbase.type
name: Message
version: 1
description: A single message from a sender to one or more organizations or people.
collection:
  display:
    icon: "ant-design:message-outlined"
  "x-terminus":
    accent: indigo
    categories: ["messages"]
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
      about:
        description: The subject matter of an object.
        type: array
        items:
          type: string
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
      bccRecipient:
        description: A sub property of recipient. The recipient blind copied on a message.
        type: array
        items:
          type: string
      ccRecipient:
        description: A sub property of recipient. The recipient copied on a message.
        type: array
        items:
          type: string
      dateRead:
        description: The date/time at which the message has been read by the recipient if a single recipient exists.
        type: string
      dateReceived:
        description: The date/time the message was received if a single recipient exists.
        type: string
      dateSent:
        description: The date/time at which the message was sent.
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
      isPartOf:
        description: Indicates an item or CreativeWork that this item, or CreativeWork (in some sense), is part of.
        type: string
      messageAttachment:
        description: A CreativeWork attached to the message.
        type: array
        items:
          type: string
      name:
        description: The name of the item.
        type: string
      recipient:
        description: A sub property of participant. The participant who is at the receiving end of the action.
        type: array
        items:
          type: string
      sameAs:
        description: URL of a reference Web page that unambiguously indicates the item's
          identity. E.g. the URL of the item's Wikipedia page, Wikidata entry, or official
          website.
        type: array
        items:
          type: string
      sender:
        description: A sub property of participant. The participant who is at the sending end of the action.
        type: array
        items:
          type: string
      toRecipient:
        description: A sub property of participant. The participant who is at the sending end of the action.
        type: array
        items:
          type: string
      url:
        description: URL of the item.
        type: string
      version:
        description: The version of the CreativeWork embodied by a specified resource.
        type: string
    required:
      - "@type"
---
A Schema.org Type

Thing > CreativeWork > Message

A single message from a sender to one or more organizations or people.
