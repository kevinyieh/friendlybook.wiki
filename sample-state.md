```
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "Bob",
                lastName: "Jones",
                postIds: [5,12,324]
                likedPostsIds: [5,11,12,25,94],
                friendsIds: [2,4,6,10,77],
                pendingFriendIds: [12,33],
                notifIds: [44,71,88,111,146,249],
                newNotifIds: [147, 249],
                profileImgUrl: "assets/profilepics/bobjones1.jpg"
            },
            26: {
                id: 26,
                firstName: "Harley",
                lastName: "Armstrong",
                mutualFriendIds: [4,6],
                profileImgUrl: "assets/profilepics/harleyarmstrong26.jpg"
            },
            77: {
                id: 77,
                firstName: "Emily",
                lastName: "Hernandez",
                mutualFriendIds: [2,4,6,10],
                postIds: [25,94],
                profileImgUrl: "assets/profilepics/emilyhernandez77.jpg"
            }
        },
        posts: {
            5: {
                id: 5,
                post: "Had a great today! Learned a lot about react and redux.",
                userId: 1,
                likerIds: [1,45,88],
                commentIds: []
            },
            12: {
                id: 12,
                post: "Just had some spoiled milk. Not feeling so well :(",
                userId: 1,
                likerIds: [1,77,112,300],
                commentIds: [17]
            },
            25: {
                id: 25,
                post: "What's with the weather these past few days!?",
                userId: 77,
                likerIds: [1,100,424,447],
                commentIds: [5,30]
            },
            94: {
                id: 94,
                post: "Is anyone else feeling extra productive this week?",
                userId: 77,
                likerIds: [1,4,163,325],
                commentIds: [7,14]
            },
            346: {
                id: 346,
                post: "Can't wait for the new iPhone!",
                userId: 77,
                likerIds: [23,124,432,555,574,601,673],
                commentIds: [43,53,122,543,652]
            }

        },
        comments: {
            5: {
                id: 17,
                comment: "I never trust the weather forecast nowadays",
                likerIds: [77],
                userId: 1
            },
            17: {
                id: 17,
                comment: "Oh no! Not expired milk!",
                likerIds: [77],
                userId: 14
            },
            30: {
                id: 30,
                comment: "Is it wrong that I actually enjoy this weather",
                likerIds: [323,414,562,748],
                userId: 133
            }
        },
        ui: {
            loading: true/false
        },
        errors: {
            login: ["Incorrect username/password combination"],
            postForm: ["Post cannot be blank"],
            commentForm: ["Comment cannot be blank"]
        },
        session: { currentUserId: 1 }
    }
}
```