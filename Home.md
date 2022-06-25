# Welcome to the HipDock Wiki!

# Feature List

## Users
Users have the ability to sign up, log in and log out
Users without an account are able to sign up as a Demo user to preview the site's features
logged-out users are not allowed to create new spots/hostings but can see a list of spots/hostings
logged-out users are not allowed to create, read or delete their bookings.
logged-in users can see their account (current spots/hostings and bookings).

## Feature 1: Spots
Users have the ability to create, read, edit and delete their own spots/hostings.

## Feature 2: Bookings
Users have the ability to create, read, and delete their own bookings.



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