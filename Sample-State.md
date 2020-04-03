```{
    entities: {
        reviews: {
            1: {
                id: 1,
                body: "My favorite hole in the wall in the entire city!",
                rating: 5,
                authorId: 4,
                businessId: 1,
            }
            2: {
                id: 2,
                body: "Food is subpar... probably wouldn't return.",
                rating: 3,
                authorId: 5,
                businessId: 2,
            }
            3: {
                id: 3,
                body: "Came here on a suprisingly busy Wednesday night, and I thought the chicken tikka masala was pretty on point.",
                rating: 4,
                authorId: 3,
                businessId: 1,
            }
            4: {
                id: 4,
                body: "My friend recommended me to come here, and I never knew Mexican food could be made this way.",
                rating: 5,
                authorId: 3,
                businessId: 4,
            }
            5: {
                id: 5,
                body: "The chicken was super dry and the food took forever to come.",
                rating: 2,
                authorId: 1,
                businessId: 3,
            }
            6: {
                id: 5,
                body: "Haven't tried the food, but the coffee here is quite exquisite!!",
                rating: 4,
                authorId: 2,
                businessId: 2,
            }
        }
        users: {
            1: {
                id: 1,
                firstName: "Ken",
                lastName: "Ting",
                authoredReviewIds: [5]
            }
            2: {
                id: 2,
                firstName: "Hercule",
                lastName: "Poirot",
                authoredReviewIds: [6]
            }
            3: {
                id: 3,
                firstName: "Sherlock",
                lastName: "Holmes",
                authoredReviewIds: [3, 4]
            }
            4: {
                id: 4,
                firstName: "Bruce",
                lastName: "Wayne",
                authoredReviewIds: [1]
            }
        }
        businesses: {
            1: {
                id: 1,
                name: "Curry Lane",
                address: "70-100 Franklin St",
                city: "New York",
                state: "NY",
                zipcode: "10013",
                opening_hours: "11AM-10PM",
                latitude: 40.717960,
                longitude: -74.004656,
                reviewIds: [1, 3],
                categoryId: [1],
            }
            2: {
                id: 2,
                name: "CoffeeHaus",
                address: "27 Wooster St",
                city: "New York",
                state: "NY",
                zipcode: "10013",
                opening_hours: "5AM-5PM",
                latitude: 40.722085,
                longitude: -74.003374,
                reviewIds: [2, 6],
                categoryId: [2, 5],
            }
            3: {
                id: 3,
                name: "Chickentisserie",
                address: "235 Mulberry St",
                city: "New York",
                state: "NY",
                zipcode: "10012",
                opening_hours: "2PM-12AM",
                latitude: 40.722778,
                longitude: -73.996093,
                reviewIds: [5],
                categoryId: [3],
            }
            4: {
                id: 4,
                name: "Taco Alarm",
                address: "80 Spring St",
                city: "New York",
                state: "NY",
                zipcode: "10012",
                opening_hours: "5PM-3AM",
                latitude: 40.722681,
                longitude: -73.998448,
                reviewIds: [4],
                categoryId: [4],
            }
        }
        categories: {
            1: {
                id: 1,
                category_name: "Indian",
            }
            2: {
                id: 2,
                category_name: "Cafe",
            }
            3: {
                id: 3,
                category_name: "Peruvian",
            }
            4: {
                id: 4,
                category_name: "Mexican",
            }
            5: {
                id: 5,
                category_name: "American",
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        reviewForm: ["Review body.rating cannot be blank"],
    },
    sessions:{ currentUserId: 1 }
}```