# Welcome to the HipDock Wiki!



# Redux State Shape

store = {
    session: {
        id,
        username,
        email,
        hashedPassword
    },
    docks: {
        dockId: {
            id,
            userId,
            name,
            about,
            address,
            city,
            state,
            price,
            imgPath
        }
    },
    bookings: {
        bookingId: {
            id,
            userId,
            listingId,
            checkIn,
            checkOut,
            user: {
                userData
            },
            listing: {
                listingData
            }
        },
    }
 }