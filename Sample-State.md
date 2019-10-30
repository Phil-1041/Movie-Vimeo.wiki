```javascript
{
  entities: {
     users: {
      21: {
         id: 21,
         username: DemoUser,
         email: "sample_email@sample.com",
         uploaded_videos: [81284],
         likes: [234, 9909, 14256, 748],
      }
     },
     videos: {
       1: {
         id: 1
         address: DemoUser,
         title: "sample_email@sample.com",
         description: [81284],
         owner: 21,
         comments: [382, 642, 1231, 8123],
       }
     },
     comments: {
       382: {
         id: 382,
         video_id: 1,
         user_id: 21,
         body: "the best video evaaaa",
         comments: [9003]
       },
       642: {
         id: 642,
         video_id: 1,
         user_id: 948,
         body: "this video is ok",
         comments: []
       },
       1231: {
         id: 1231,
         video_id: 1,
         user_id: 84,
         body: "beautiful video! I love it.",
         comments: []
       },
       8123: {
         id: 8123,
         video_id: 1,
         user_id: 418,
         body: "Rad and Trippy!",
         comments: []
       },
       9003: {
         id: 9003,
         video_id: 1,
         user_id: 21,
         body: "Thank you!",
         comments: []
       }
     },
     likes: {
       234: {
         id: 234,
         video_id: 1,
         user_id: 7256,
       },
       9909: {
         id: 9909,
         video_id: 1,
         user_id: 674,
       },
       14256: {
         id: 14256,
         video_id: 1,
         user_id: 1520,
       },
       748: {
         id: 748,
         video_id: 1,
         user_id: 54,
       }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    uploadVid: ["Video is not the correct format"],
    comment: ["Comment cannot be blank"],
  },
  session: { currentUserId: 21 }
}
```