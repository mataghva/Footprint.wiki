## Sample state

```
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "Amir",
                lastName: "Khorami",
                email: "amir@gmail.com"
            }
            2: {
                id: 2,
                firstName: "John",
                lastName: "Brown",
                email: "john@example.com"
            }
        }
        trails: {
            1: {
                id: 1,
                name: "Alvarado Park, Tilden Park and Wildcat Canyon Regional Park"
                shortDescr: "Alvarado Park, Tilden Park and Wildcat Canyon Regional Park is a 21.6 mile moderately 
                            trafficked loop trail located near San Pablo, California that features beautiful wild 
                            flowers and is rated as moderate.",
                description: "This loop offers you with the beautiful view of the San Francisco Bay and surrounding 
                            mountains. This is a long loop covers two regional parks: Wildcat Canyon and Tilden. 
                            You will climb up four peaks: Vollmer Peak, Chaparral Peak, Grizzly Peak, and Wildcat Peak.",
                length: 21.6,
                latitude: 37.8825,
                longitude: 122.22959,
                elevationGain: 3549,
                difficulty: "moderate",
                usage: "Hiking",
                routeType: "Loop",
                feature: "Wildflowers",
                rating: 3.8,
                parkId: 1
            }
            2: {
                id: 2,
                name: "San Pablo Ridge Trail",
                shortDescr: "A pleasant loop trail in Alvarado park and access to Wildcat Canyon Regional Park.",
                description: "San Pablo Ridge Trail is a 7 mile moderately trafficked loop trail located near Richmond, 
                            California that features beautiful wild flowers and is rated as difficult. The trail is 
                            primarily used for hiking, running, nature trips, and mountain biking and is accessible year-round. 
                            Dogs are also able to use this trail.",
                length: 7,
                latitude: 37.95199,
                longitude: 122.31786,
                elevationGain: 1233,
                difficulty: "hard",
                usage: "Hiking",
                routeType: "Running",
                feature: "Forest",
                rating: 4.2,
                parkId: 1
            }
        }
        parks: {
            1: {
                id: 1,
                name: "Alverado Park",
                description: "Explore the most popular trails in Alvarado Park with hand-curated trail maps 
                            and driving directions as well as detailed reviews and photos from hikers, 
                            campers and nature lovers like you",
                acreage: ,
                rating: 4,
            }
            2: {
                id: 2,
                name: "Rocky Mountain National Park",
                description: "Rocky Mountain National Park is one of the most popular natural parks featuring 76 
                            mountains each over 10 thousand feet high. Equally enjoyable on foot or from your car, 
                            there are four separate ecosystems: montane, subalpine, alpine tundra, and riparian. 
                            Each has its own wildlife, beautiful scenery including alpine lakes, fantastic summits, 
                            and stunning views. ",
                acreage: 265807,
                rating: 5
            }
        }
        reviews: {
            1: {
                id: 1,
                title: "Favorite trail",
                body: "This is one of my favorite spots for all occasions. Good for leisurely walks, good for running, 
                        good for a nice hike. The best way is to park at the very beginning of entrance and take the 
                        steepest options all the way to the two ‘double bump’ hills, going clockwise. 
                        Counter clockwise is easier, in my opinion.",
                userId: 1,
                trailId: 2,
                rating: 4
            }
            2: {
                id: 2,
                title: "Great trail but terrible routing",
                body: "Great trail but terrible routing. Would be nice if it followed a more intuitive path.",
                userId: 2,
                trailId: 1,
                rating: 3
            }
        }
    }
    ui: {
        loading: true/false,
        modal: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        review: ["title cannot be blank"],
    },
    session: { currentUserId: 2 }
}
```