```js

store = {
  session: {},
  Spots: { /* response will include this if grabbing all spots */
    allSpots: {
      [spotId]: {
        spotData,
      },
      optionalOrderedList: [],
    },
 
    singleSpot: { /* response will include this if grabbing single spot */
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    },
  },
  spotImgs: {},
  reviews: {
    Spot: { /* response will include this if grabbing a single review */
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },

    user: { /* response will include this if grabbing a user's reviews */
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
      optionalOrderedList: [],
    },
  },
  bookings: {
    user: { /* response will include this if the user is also the owner of the spot */
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        },
      },
      optionalOrderedList: [],
    },
    spot: {
      [bookingId]: {
        bookingData,
      },
      optionalOrderedList: [],
    },
  },
};```