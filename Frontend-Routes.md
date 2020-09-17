* `Root`
    - `App`
        - `NavBar`
        - `main component goes here`

The following routes, defined in `App`, will render components under `NavBar` (except for `Login`)

* `/`
    - `Login`
    - `Main`
        - `SideNav`
        - `PostForm`
        - `Newsfeed`
            - `NewsfeedItem`
        - `Communication`
    - `Signup`

The root will either be the login page/ signup modal or the main content.

* `/users/:userid`
    - `ProfileHeader`
    - `ProfileBio`
        - `BasicInfo`
        - `Photos`
            - `PhotoItem`
        - `Friends`
    - `PostForm`
    - `Wall`
        - `WallItem`

When the user is on their own page, they will have additional features (delete/edit posts). Photos are bonus.

* `/:userid/posts/:postid`
    - `Post`

When the user is on their own post, they will have additional features (delete/edit posts)

## BONUS 
* `/messages/:userid`
    - `Chats`
        - `ChatItem`
    - `Conversation`
        - `Message`
    - `ConvoProfile`
        - `SharedPhotos`

All posts should have an optional `PhotoItem` that, when clicked on, will turn into a modal.