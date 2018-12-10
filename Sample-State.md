``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: user1@gmail.com,
                firstName: Mr,
                lastName: Crabs
            }
            2: {
                id: 2,
                email: user2@gmail.com,
                firstName: Sheldon,
                lastName: Plankton
            }
            3: {
                id: 3,
                email:user3@gmail.com,
                firstname: Spongebob,
                lastName: Squarepants
            }
        }
        Buisnesses: {
            1: {
                id: 1
                name: The Krusty Krab,
                address: 123 some steet,
                category: resturaunt,
                city: Bikini Bottom,
                state: under the sea,
                owner_id: 1,
                price: $$$,
                phoneNumber: 123-4567,
                hours: 
            }
            2: {
                id: 2
                name: Chum Bucket,
                address: 128 some steet,
                category: resturaunt,
                city: Bikini Bottom,
                state: under the sea,
                owner_id: 2,
                price: $$,
                phoneNumber: 123-7890,
                hours: 
            }
        }
        reviews: {
            1: {
                userId: 3,
                buisnessId: 1,
                raiting: 5,
                body: "the Krabby patty is amazing"
            }
        }
    }
    session: {
        currentUser: 3
    }
}
```