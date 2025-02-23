const mockReduxStore = {
  session: {
    user: {
      id: 1,
      username: "Demo",
      email: "demo@aa.io",
      avatar: null, // По умолчанию
      bio: null,
      interests: null,
      friends: [2, 3], // ID друзей (из friendships seed)
    },
  },

  categories: {
    allCategories: {
      1: { id: 1, name: "Hiking" },
      2: { id: 2, name: "Rafting" },
      3: { id: 3, name: "Camping" },
      4: { id: 4, name: "Climbing" },
      5: { id: 5, name: "Snow Sports" },
      6: { id: 6, name: "ATV/Bikes" },
    },
  },

  locations: {
    allLocations: {
      1: {
        id: 1,
        categoryId: 1,
        ownerId: 1,
        name: "Longs Peak",
        city: "Estes Park",
        description: "One of Colorado's famous 14ers.",
        height: 4346.0,
        difficulty: "Hard",
        distance: 14.5,
        bestSeason: "Summer",
        avgRating: 4.5,
        totalReviews: 2,
        previewImage: "https://static.cozycozy.com/images/catalog/bg2/horizontal-estes-park.jpg",
      },
      2: {
        id: 2,
        categoryId: 1,
        ownerId: 1,
        name: "Maroon Bells",
        city: "Aspen",
        description: "Iconic twin peaks.",
        height: 4270.0,
        difficulty: "Medium",
        distance: 12.0,
        bestSeason: "Summer-Fall",
        avgRating: 4.7,
        totalReviews: 2,
        previewImage: "https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhX3WN0InOdeFOJdu7QnIHOq_96ZVIK10cGj1JAM6xfOjlyqZYrkWd3JG5E7e-oXOQG_ByYdYZoZdn8sxlrOxhH2GALKcYFXl2RgV_ElZLCnpVVA8GKDeS68ptL-kJBN8LGMRt5X8MFkxLx/s800/MaroonBells_Aspen14_2.jpg",
      },
    },
    locationDetails: {
      1: {
        id: 1,
        name: "Longs Peak",
        description: "One of Colorado's famous 14ers.",
        height: 4346.0,
        difficulty: "Hard",
        distance: 14.5,
        bestSeason: "Summer",
        avgRating: 4.5,
        totalReviews: 2,
        owner: {
          id: 1,
          username: "Demo",
        },
        images: [
          { id: 1, url: "https://static.cozycozy.com/images/catalog/bg2/horizontal-estes-park.jpg", preview: true },
          { id: 2, url: "https://haydenslandscapes.com/images/07/LongsPeak.jpg", preview: false },
        ],
      },
    },
  },

  reviews: {
    reviewsByLocation: {
      1: [
        { id: 1, userId: 2, stars: 5, text: "Absolutely stunning hike!" },
        { id: 2, userId: 3, stars: 4, text: "Very challenging, but worth it!" },
      ],
      2: [
        { id: 3, userId: 4, stars: 5, text: "Maroon Bells is breathtaking." },
        { id: 4, userId: 5, stars: 4, text: "Amazing but crowded." },
      ],
    },
  },

  events: {
    allEvents: {
      1: {
        id: 1,
        locationId: 7,
        userId: 1,
        title: "Spring Hiking Adventure",
        description: "Join us for an amazing hike at Humble Peak.",
        date: "2025-03-22",
        maxParticipants: 5,
        participants: [2, 4, 5, 6],
      },
    },
    eventDetails: {
      1: {
        id: 1,
        title: "Spring Hiking Adventure",
        description: "Join us for an amazing hike at Humble Peak.",
        date: "2025-03-22",
        maxParticipants: 5,
        location: {
          id: 7,
          name: "Humble Peak",
          city: "Westcliffe",
        },
        participants: [
          { id: 2, username: "Marnie" },
          { id: 4, username: "Alice" },
          { id: 5, username: "Charlie" },
          { id: 6, username: "Dave" },
        ],
        comments: [
          { id: 1, userId: 2, message: "What time are we starting?" },
          { id: 2, userId: 4, message: "I think 7 AM would be better." },
        ],
      },
    },
  },

  friends: {
    list: {
      2: { id: 2, username: "Marnie" },
      3: { id: 3, username: "Bobbie" },
    },
    pendingRequests: [],
  },
};
