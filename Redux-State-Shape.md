## Session (User Authentication)
- `session`
  - `user`
    - `id`: 1
    - `username`: "Demo"
    - `email`: "demo@aa.io"
    - `avatar`: null
    - `bio`: null
    - `interests`: null
    - `friends`: [2, 3]

## Categories
- `categories`
  - `allCategories`
    - `1`: { **id**: 1, **name**: "Hiking" }
    - `2`: { **id**: 2, **name**: "Rafting" }
    - `3`: { **id**: 3, **name**: "Camping" }
    - `4`: { **id**: 4, **name**: "Climbing" }
    - `5`: { **id**: 5, **name**: "Snow Sports" }
    - `6`: { **id**: 6, **name**: "ATV/Bikes" }

## Locations
- `locations`
  - `allLocations`
    - `1`
      - **id**: 1
      - **categoryId**: 1
      - **ownerId**: 1
      - **name**: "Longs Peak"
      - **city**: "Estes Park"
      - **description**: "One of Colorado's famous 14ers."
      - **height**: 4346.0
      - **difficulty**: "Hard"
      - **distance**: 14.5
      - **bestSeason**: "Summer"
      - **avgRating**: 4.5
      - **totalReviews**: 2
      - **previewImage**: "https://static.cozycozy.com/images/catalog/bg2/horizontal-estes-park.jpg"
  - `locationDetails`
    - `1`
      - **id**: 1
      - **name**: "Longs Peak"
      - **description**: "One of Colorado's famous 14ers."
      - **height**: 4346.0
      - **difficulty**: "Hard"
      - **distance**: 14.5
      - **bestSeason**: "Summer"
      - **avgRating**: 4.5
      - **totalReviews**: 2
      - **owner**
        - **id**: 1
        - **username**: "Demo"
      - **images**
        - `1`: { **id**: 1, **url**: "https://static.cozycozy.com/images/catalog/bg2/horizontal-estes-park.jpg", **preview**: true }
        - `2`: { **id**: 2, **url**: "https://haydenslandscapes.com/images/07/LongsPeak.jpg", **preview**: false }

## Reviews
- `reviews`
  - `reviewsByLocation`
    - `1`
      - `1`: { **id**: 1, **userId**: 2, **stars**: 5, **text**: "Absolutely stunning hike!" }
      - `2`: { **id**: 2, **userId**: 3, **stars**: 4, **text**: "Very challenging, but worth it!" }

## Events
- `events`
  - `allEvents`
    - `1`
      - **id**: 1
      - **locationId**: 7
      - **userId**: 1
      - **title**: "Spring Hiking Adventure"
      - **description**: "Join us for an amazing hike at Humble Peak."
      - **date**: "2025-03-22"
      - **maxParticipants**: 5
      - **participants**: [2, 4, 5, 6]
  - `eventDetails`
    - `1`
      - **id**: 1
      - **title**: "Spring Hiking Adventure"
      - **description**: "Join us for an amazing hike at Humble Peak."
      - **date**: "2025-03-22"
      - **maxParticipants**: 5
      - **location**
        - **id**: 7
        - **name**: "Humble Peak"
        - **city**: "Westcliffe"
      - **participants**
        - `1`: { **id**: 2, **username**: "Marnie" }
        - `2`: { **id**: 4, **username**: "Alice" }
        - `3`: { **id**: 5, **username**: "Charlie" }
        - `4`: { **id**: 6, **username**: "Dave" }
      - **comments**
        - `1`: { **id**: 1, **userId**: 2, **message**: "What time are we starting?" }
        - `2`: { **id**: 2, **userId**: 4, **message**: "I think 7 AM would be better." }

## Friends
- `friends`
  - `list`
    - `2`: { **id**: 2, **username**: "Marnie" }
    - `3`: { **id**: 3, **username**: "Bobbie" }
  - `pendingRequests`: []
