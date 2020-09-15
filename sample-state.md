```
{
    entities: {
        users: {
            1: {
                id: 1,
                first_name: "Bob",
                last_name: "Jones",
                postIds: [5,12,324]
                likedPostsIds: [5,11,12,25,94],
                friendsIds: [2,4,6,10,77],
                pendingFriendIds: [12,33],
                notifIds: [44,71,88,111,146,249],
                newNotifIds: [147, 249]
            },
            26: {
                id: 26,
                first_name: "Harley",
                last_name: "Armstrong",
                mutualFriendIds: [4,6]
            },
            77: {
                id: 77,
                first_name: "Harley",
                last_name: "Armstrong",
                mutualFriendIds: [2,4,6,10],
                postIds: [25,94]
            }
        },
        posts: {
            5: {
                id: 5,
                post: "Had a great today! Learned a lot about react and redux.",
                user_id: 1,
                likerIds: [1,45,88],
                commentIds: []
            },
            12: {
                id: 12,
                post: "Just had some spoiled milk. Not feeling so well :(",
                user_id: 1,
                likerIds: [1,77,112,300],
                commentIds: [17]
            },
            25: {
                id: 25,
                post: "What's with the weather these past few days!?",
                user_id: 77,
                likerIds: [1,100,424,447],
                commentIds: [5,30]
            },
            94: {
                id: 25,
                post: "Is anyone else feeling extra productive this week?",
                user_id: 77,
                likerIds: [1,4,163,325],
                commentIds: [7,14]
            },
        },
        

    }
}
```