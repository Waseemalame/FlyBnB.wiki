```store = {
    session: {},
    listings: {
        listingId: {
            ListingData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    reviews: {
        reviewId: {
            reviewData,
            user: {userData of user that created review}.
            listing: {listingData for the review}
        },
        optionalOrderedList: []
    }
}