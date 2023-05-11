```js
{
    entities: {
        games: {
            4: {
                _id: 4
                coordinates: {
                    lat: 40.73165306920987,
                    lng: -73.99843062704309
                },
                sport: "Badminton",
                skillLevel: "Advanced",
                description: "Let's have a friendly but competitive game of badminton. No sore losers allowed.",
                host: "kingamin",
                attendees: ["pedrokim", "bigskysteve"]
                maxCapacity: 4,
                time: {
                    hours: 11,
                    minutes: 00
                },
                date: {
                    month: 5,
                    day: 10,
                    year: 2023
                },
                title: "Advanced Badminton Doubles Game"
            },
            10: {
                coordinates: {
                    lat: 40.726476388361114,
                    lng: -73.98150462775097
                },
                sport: "Basketball",
                skillLevel: "Intermediate",
                attendees: ["clarence"],
                description: "Need 10 people for a full-court game.",
                host: "clarence",
                maxCapacity: 10,
                time: {
                    hours: 16,
                    minutes: 15
                },
                date: {
                    month: 4,
                    day: 23,
                    year: 2023
                },
                title: "Bball at Washington Sq"
            }
        },
        users: {
                username: "clarence",
                email: "clarence@gmail.com",
                bio: "Darts aren't the only thing I'll be throwing tonight.",
                borough: "Brooklyn",
                favoriteSport: "Darts",
                name: "Clarence Smith",
                hashedPassword: "fj834huf892jhjfdsa883321hjl"
               },
               {
                username: "pedrokim",
                email: "pedrokim@gmail.com",
                bio: "I am a soccer fanatic with luscious locks.",
                borough: "Queens",
                favoriteSport: "Soccer",
                name: "Peter Kim",
                hashedPassword: bcrypt.hashSync('password', 10)
               }
           }
       }
}
```