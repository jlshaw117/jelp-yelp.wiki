``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "user1@gmail.com",
                firstName: "Mr",
                lastName: "Crabs"
            }
            2: {
                id: 2,
                email: "user2@gmail.com",
                firstName: "Sheldon",
                lastName: "Plankton"
            }
            3: {
                id: 3,
                email:"user3@gmail.com",
                firstname: "Spongebob",
                lastName: "Squarepants"
            }
        }
        buisnesses: {
            1: {
                id: 1
                name: "The Krusty Krab",
                address: "123 some steet",
                city: "Bikini Bottom",
                state: "under the sea",
                owner_id: 1,
                price: "$$$",
                phoneNumber: "123-4567",
                hours: 
            }
            2: {
                id: 2
                name: "Chum Bucket",
                address: "128 some steet",
                city: "Bikini Bottom",
                state: "under the sea",
                owner_id: 2,
                price: "$$",
                phoneNumber: "123-7890",
                hours: 
            }
        }
        reviews: {
            1: {
                id: 1
                userId: 3,
                buisnessId: 1,
                raiting: 5,
                body: "the Krabby patty is amazing"
            }
        }
        tags: {
            1: {
                id: 1,
                name: 'Resturaunt'
            }
        }
        taggings: {
            1: {
                id: 1
                tag_id: 1,
                buisness_id:1
            }
            2: {
                id: 2
                tag_id: 1,
                buisness_id:2
            }
        }
    }
    session: {
        currentUser: 3
    }
    errors: {
        session: ['Invalid Credentials'],
        signup: ['email already take', 'password to short']
    }
}
```