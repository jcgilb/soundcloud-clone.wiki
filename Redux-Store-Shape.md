## Pseudo code for the state of the Redux store: 
```js

store = {
    Songs: {
        allSongs: {
            [songId]: {
                id,
                userId,
                albumId,
                title,
                description,
                url,
                numPlays,
                createdAt,
                updatedAt,
                previewImage,
            },
        },
        currentSong: {
            id,
            userId,
            albumId,
            title,
            description,
            url,
            numPlays,
            createdAt,
            updatedAt,
            previewImage,
            Artist: {
                id,
                username,
                previewImage
            },
            Album: {
                id,
                title,
                previewImage
            },
        },
    },

    singleSong: {
        [songId]: {
            id,
            userId,
            albumId,
            title,
            description,
            url,
            numPlays,
            createdAt,
            updatedAt,
            previewImage,
            Artist: {
                id,
                username,
                previewImage
            },
            Album: {
                id,
                title,
                previewImage
            },
        },
    },
    Comments: {
        allComments: {
            [commentId]: {
                id,
                songId,
                userId,
                body,
                createdAt,
                updatedAt
            },

        },
        singleComment: {
            [commentId]: {
                    id,
                userId,
                songId,
                createdAt,
                updatedAt,
                body,
            },
            User: {
                id,
                username,
                previewImage
            },
        }
    }
}

```

