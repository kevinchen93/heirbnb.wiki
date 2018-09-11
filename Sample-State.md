# Sample State
```
{
  entities: {
    listings: {
      1: {
        id: 1,
        title: "10 minute walk to Times Square",
        description: "Keurig coffee maker, sweet suite!"
        hostId: 25,
        imageUrl: 'newyork.jpg',
        reviewIds: [1,2,3,4,...],
        photoIds: [5,6,7,8,9,...]
      },
      2: {
        id: 2,
        title: "Private upper unit with view",
        description: "Keurig coffee maker, 2 king-sized beds",
        hostId: 37,
        imageUrl: 'losangeles.jpg',
        reviewIds: [1,4,9,16,...],
        photoIds: [10,11,12,...]
      },
      3: {
        id: 3,
        title: "2 minute drive to Jones Beach",
        description: "Keurig coffee maker, 2 bathrooms"
        hostId: 93,
        imageUrl: 'longisland.jpg',
        reviewIds: [1,2,3,4,5,6,7,...],
        photoIds: [92,93,...]
      }
    },
    users: {
      25: {
        id: 25,
        username: "christian g",
        bio: "hi there",
        imageUrl: "https://christiang.jpg",
        reviewedIds: [5,11,...]
      }
      37: {
        id: 37,
        username: "bosco w",
        bio: "yes hello",
        imageUrl: "https://boscow.jpg",
        reviewedIds: [5,11,...]
      },
      39: {
        id: 39,
        username: "tavia y",
        bio: "okay",
        imageUrl: "https://taviay.jpg",
        reviewedIds: [5,6,...]
      },
      93: {
        id: 93,
        username: "kevin c",
        bio: "...",
        imageUrl: "https://kevinc.jpg",
        reviewedIds: [5,6,...]
      }
    },
    bookings: {
      1: {
        id: 1,
        guestId: 93,
        listingId: 1,
        startDate: 2018-09-05,
        endDate: 2018-09-12
      }
    },
    reviews: {
       1: {
         id: 1,
         reviewer_id: 2,
         listingId: 1,
         rating: 5,
         body: "Ahmazing."
       }
    },
    photos: {
       1: {
         id: 1,
         listingId: 1,
         imageUrl: "blah.jpg"
       },
       2: {
         id: 2,
         listingId: 2,
         imageUrl: "blah2.jpg"
       }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Must include a body"]
  },
  session: { 
    id: 93 
  }
}
```