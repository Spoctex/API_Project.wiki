```
store = {
  session: {
    user: {}
    },
  groups: {
    allGroups: {
      [groupId]: {
        groupData,
      }
    },
    singleGroup: {
      groupData,
      GroupImages: [imagesData],
      Organizer: {
        organizerData,
      },
      Venues: [venuesData],
      Events: [eventsData]
    }
  },
  events: {
    allEvents: {
      [eventId]: {
        eventData,
        Group: {
          groupData
        },
        Venue: {
          venueData,
        }
      }
    },
    singleEvent: {
      eventData,
      Group: {
        groupData,
      },
      Venue: {
        venueData,
      },
      EventImages: [imagesData]
    }
  }
};
```