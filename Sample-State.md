```JS
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Get Off of My Cloud",
        userId: 25,
      },
      2: {
        id: 2,
        title: "Cloud Nine",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "Stuck Inside a Cloud",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "Marshmallow",
        songIds: [1, 2],        
      },
      25: {
        id: 25,
        username: "Cloud Walkers",
        songIds: [3]
      }
    },
    comments: {
      10: {
        commentId: 11,
        songId: 1,
      },
      11: {
        commentId: 25,
        songId: 1,
      },
      12: {
        commentId: 25,
        songId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}