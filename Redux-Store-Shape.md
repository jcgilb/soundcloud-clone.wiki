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
                createdAt,
                updatedAt,
                previewImage,
            },
            orderedList: [...songId],
        },
        singleSong: {
            [songId]: {
                id,
                userId,
                albumId,
                title,
                description,
                url,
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
    },
    Playlists: {
        allPlaylists: {
            [playlistId]: {
                id,
                userId,
                name,
                createdAt,
                updatedAt,
                previewImage,
            },
            orderedList: [...songId],
        },
        singlePlaylist: {
            [playlistId]: {
                id,
                userId,
                name,
                createdAt,
                updatedAt,
                previewImage,
                Songs: {
                    id,
                    userId,
                    albumId,
                    title,
                    description,
                    url,
                    createdAt,
                    updatedAt,
                    previewImage,
                }
            },
        },
        playlistSong: {
            [playlistSongId]: {
                id,
                playlistId,
                songId,
            },
        },
    }
}
```

