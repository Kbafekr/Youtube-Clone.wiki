```
session: {
        user: {
            id, firstName, lastName, channelName, email, password, previewImageUrl
        },
    },
    videos: {
        allVideos: {
            [videoId]: {
                id, userId, title, description, video_url,
                User: { id, firstName, lastName,  previewImageUrl },
            },
        },
    },
    comments: {
            [commentId]: {
                id, imageId, userId, body,
            },
        },
};
```