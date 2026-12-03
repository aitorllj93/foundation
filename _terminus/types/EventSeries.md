---
kind: mdbase.type
name: EventSeries
version: 1
description: A series of Events. Included events can relate with the series using the superEvent property.
collection:
  display:
    icon: "calendar-range"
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
      description:
        description: A description of the item.
        type: string
      disambiguatingDescription:
        description: A sub property of description. A short description of the item used to disambiguate from other, similar items. Information from other properties (in particular, name) may be necessary for the description to be useful for disambiguation.
        type: string
      doorTime:
        description: The time admission will commence.
        type: string
      duration:
        description: The duration of the item (movie, audio recording, event, etc.) in ISO 8601 duration format.
        type: string
      endDate:
        description: The end date and time of the item (in ISO 8601 date format).
        type: string
      eventSchedule:
        description: "Associates an Event with a Schedule. There are circumstances where it is preferable to share a schedule for a series of repeating events rather than data on the individual events themselves. For example, a website or application might prefer to publish a schedule for a weekly gym class rather than provide data on every event. A schedule could be processed by applications to add forthcoming events to a calendar. An Event that is associated with a Schedule using this property should not have startDate or endDate properties. These are instead defined within the associated Schedule, this avoids any ambiguity for clients using the data. The property might have repeated values to specify different schedules, e.g. for different months or seasons."
        type: array
        items:
          type: string
      eventStatus:
        description: An eventStatus of an event represents its status; particularly useful when an event is cancelled or rescheduled.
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
      name:
        description: The name of the item.
        type: string
      organizer:
        description: An organizer of an Event.
        type: array
        items:
          type: string
      previousStartDate:
        description: Used in conjunction with eventStatus for rescheduled or cancelled events. This property contains the previously scheduled start date. For rescheduled events, the startDate property should be used for the newly scheduled start date. In the (rare) case of an event that has been postponed and rescheduled multiple times, this field may be repeated.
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
      startDate:
        description: The start date and time of the item (in ISO 8601 date format).
        type: string
      subEvent:
        description: "An Event that is part of this event. For example, a conference event includes many presentations, each of which is a subEvent of the conference. Inverse property: superEvent"
        type: array
        items:
          type: string
      superEvent:
        description: "An event that this event is a part of. For example, a collection of individual music performances might each have a music festival as their superEvent. Inverse property: subEvent"
        type: string
      url:
        description: URL of the item.
        type: string
      workFeatured:
        description: "A work featured in some event, e.g. exhibited in an ExhibitionEvent. Specific subproperties are available for workPerformed (e.g. a play), or a workPresented (a Movie at a ScreeningEvent)."
        type: array
        items:
          type: string
      workPerformed:
        description: A work performed in some event, for example a play performed in a TheaterEvent.
        type: array
        items:
          type: string
    required:
      - "@type"
---
A Schema.org Type

Thing > Event > EventSeries
Thing > Intangible > Series > EventSeries

A series of Events. Included events can relate with the series using the superEvent property.

An EventSeries is a collection of events that share some unifying characteristic. For example, "The Olympic Games" is a series, which is repeated regularly. The "2012 London Olympics" can be presented both as an Event in the series "Olympic Games", and as an EventSeries that included a number of sporting competitions as Events.

The nature of the association between the events in an EventSeries can vary, but typical examples could include a thematic event series (e.g. topical meetups or classes), or a series of regular events that share a location, attendee group and/or organizers.

EventSeries has been defined as a kind of Event to make it easy for publishers to use it in an Event context without worrying about which kinds of series are really event-like enough to call an Event. In general an EventSeries may seem more Event-like when the period of time is compact and when aspects such as location are fixed, but it may also sometimes prove useful to describe a longer-term series as an Event.