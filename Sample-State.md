```JS
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Get Off of My Cloud",
        userId: 25,
        songFile: 'https://s3.amazonaws.com/CumulusNote/Get_off_my_cloud.mp3',
        Comments: [11, 25]
      },
      2: {
        id: 2,
        title: "Cloud Nine",
        userId: 25,
        songFile: 'https://s3.amazonaws.com/CumulusNote/Cloud_Nine.mp3',
        Comments: []
      },
      3: {
        id: 3,
        title: "Stuck Inside a Cloud",
        userId: 11,
        songFile: 'https://s3.amazonaws.com/CumulusNote/Stuck_Inside_a_Cloud.mp3',
        Comments: [26]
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
        id: 10,
        songId: 1,
        body: "Nice Song",
        userId: 11,
      },
      11: {
        id: 11,
        songId: 1,
        body: "Meh it was ok",
        userId: 25,
      },
      12: {
        id: 12,
        songId: 3,
        body: "Cool song dude",
        userId: 11,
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