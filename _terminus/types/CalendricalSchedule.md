---
kind: mdbase.type
name: CalendricalSchedule
version: 1
description: A Schedule whose recurrence is defined in terms of a Calendar, astronomical events, or Cycles rather than the Gregorian calendar. All properties present are combined conjunctively, and dayOffset is applied to the resulting days.
collection:
  display:
    icon: "calendar-clock"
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
      after:
        description: Restricts this schedule so that, for each day matched by the referenced Schedule, only the first matching day strictly later than it is retained.
        type: string
      byAnchor:
        description: The name of a CalendarDayAnchor, defined by scheduleCalendar, on which the schedule matches (e.g. "Idus").
        type: string
      byAstronomicalEvent:
        description: An astronomical event on which the schedule matches.
        oneOf:
          - title: NewMoon
            const: NewMoon
            description: The new moon.
          - title: FirstQuarterMoon
            const: FirstQuarterMoon
            description: The first quarter of the moon.
          - title: FullMoon
            const: FullMoon
            description: The full moon.
          - title: LastQuarterMoon
            const: LastQuarterMoon
            description: The last quarter of the moon.
          - title: MarchEquinox
            const: MarchEquinox
            description: The equinox occurring in March.
          - title: JuneSolstice
            const: JuneSolstice
            description: The solstice occurring in June.
          - title: SeptemberEquinox
            const: SeptemberEquinox
            description: The equinox occurring in September.
          - title: DecemberSolstice
            const: DecemberSolstice
            description: The solstice occurring in December.
      byCyclePosition:
        description: The 1-based position within scheduleCycle on which the schedule matches. For cycles counted in years, every day of that year matches, to be narrowed by other properties.
        type: integer
      byDay:
        description: Defines the day(s) of the week on which a recurring Event takes place. May be specified using either DayOfWeek, or alternatively Text conforming to iCal's syntax for byDay recurrence rules.
        anyOf:
          - type: string
          - enum:
              - Monday
              - Tuesday
              - Wednesday
              - Thursday
              - Friday
              - Saturday
      byMonth:
        description: Defines the month(s) of the year on which a recurring Event takes place. Specified as an Integer between 1-12. January is 1.
        type: integer
      byMonthDay:
        description: Defines the day(s) of the month on which a recurring Event takes place. Specified as an Integer between 1-31.
        type: integer
      byMonthWeek:
        description: Defines the week(s) of the month on which a recurring Event takes place. Specified as an Integer between 1-5. For clarity, byMonthWeek is best used in conjunction with byDay to indicate concepts like the first and third Mondays of a month.
        type: integer
      dayOffset:
        description: A signed number of days by which each matched day is shifted. Resolved according to the rules of scheduleCalendar, not by plain day arithmetic.
        type: integer
      duration:
        description: The duration of the item (movie, audio recording, event, etc.) in ISO 8601 duration format.
        type: string
      endDate:
        description: The end date and time of the item (in ISO 8601 date format).
        type: string
      endTime:
        description: "The endTime of something. For a reserved event or service (e.g. FoodEstablishmentReservation), the time that it is expected to end. For actions that span a period of time, when the action was performed. E.g. John wrote a book from January to December. For media, including audio and video, it's the time offset of the end of a clip within a larger file. Note that Event uses startDate/endDate instead of startTime/endTime, even when describing dates with times. This situation may be clarified in future revisions."
        type: string
      exceptDate:
        description: "Defines a Date or DateTime during which a scheduled Event will not take place. The property allows exceptions to a Schedule to be specified. If an exception is specified as a DateTime then only the event that would have started at that specific date and time should be excluded from the schedule. If an exception is specified as a Date then any event that is scheduled for that 24 hour period should be excluded from the schedule. This allows a whole day to be excluded from the schedule without having to itemise every scheduled event."
        type: string
      repeatCount:
        description: Defines the number of times a recurring Event will take place.
        type: integer
      repeatFrequency:
        description: Defines the frequency at which Events will occur according to a schedule Schedule. The intervals between events should be defined as a Duration of time.
        type: string
      scheduleCalendar:
        description: The calendar in which byMonth, byMonthDay, and byDay are interpreted. If omitted, the historical civil calendar is assumed (Julian before 15 October 1582, Gregorian afterwards).
        type: string
      scheduleCycle:
        description: The cycle in which byCyclePosition is counted.
        type: string
      scheduleTimezone:
        description: Indicates the timezone for which the time(s) indicated in the Schedule are given. The value provided should be among those listed in the IANA Time Zone Database.
        type: string
      startDate:
        description: The start date and time of the item (in ISO 8601 date format).
        type: string
      startTime:
        description: "The startTime of something. For a reserved event or service (e.g. FoodEstablishmentReservation), the time that it is expected to start. For actions that span a period of time, when the action was performed. E.g. John wrote a book from January to December. For media, including audio and video, it's the time offset of the start of a clip within a larger file. Note that Event uses startDate/endDate instead of startTime/endTime, even when describing dates with times. This situation may be clarified in future revisions."
        type: string
    required:
      - "@type"
---
Thing > Intangible > Schedule > CalendricalSchedule

A Schedule whose recurrence is defined in terms of a Calendar, astronomical events, or Cycles rather than the Gregorian calendar. All properties present are combined conjunctively, and dayOffset is applied to the resulting days.