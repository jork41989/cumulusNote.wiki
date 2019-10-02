```JS
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Get Off of My Cloud",
        userId: 25,
        songFile: 'https://s3.amazonaws.com/CumulusNote/Get_off_my_cloud.mp3',
      },
      2: {
        id: 2,
        title: "Cloud Nine",
        userId: 25,
        songFile: 'https://s3.amazonaws.com/CumulusNote/Cloud_Nine.mp3',
      },
      3: {
        id: 3,
        title: "Stuck Inside a Cloud",
        userId: 11,
        songFile: 'https://s3.amazonaws.com/CumulusNote/Stuck_Inside_a_Cloud.mp3',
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
    songForm: ["Song needs title!"],
  },
  session: { currentUserId: 25 }
}