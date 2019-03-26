```{
  entities: {
    users: {
      1: {
        id: 1,
        username: juneberry
        firstName: Juniper
        lastName: Moore
        location: Chicago
        photoUrl: "#"
        boardIds: [1, 3, 4, 7, 9]
        pinJoinIds: [1, 2, 5, 6, 7, 10, 11 ... ]
        followerIds: [2, 4, 6, 8]
        followedUserIds: [2, 6]
        followedBoardIds: [2, 6, 10]
      }
      2: {
        id: 2,
        boardIds: [2, 5, 6, 8]
        pinJoinIds: [3, 4, 8, 9, 12, 13, 14 ... ]
        username: theredkite
        firstName: Nora
        lastName:
        location: Germany
        photoUrl: "#"
        followerIds: [1]
        followedUserIds: [1]
        followedBoardIds: [3, 4]
      }
    },
    boards: {
      1: {
        id: 1,
        creatorId: 1
        pinJoinIds: [1, 2, 7, 11]
        followerIds: [4, 7]
        name: Kitchen Fun
        description: Some really recipes I want to try
        isPublic: true
      },
      2: {
        id: 2,
        creatorId: 2
        pinJoinIds: [3, 4, 12, 13, 14]
        followerIds: [1, 5, 9]
        name: Video Games
        description: My favorite games
        isPublic: true
      },
      3: {
        id: 1,
        creatorId: 1
        pinJoinIds: [5, 6, 7, 11]
        followerIds: [4, 7]
        name: Plants
        description: so green!
        isPublic: true
      },
    pins: {
      1: {
        id: 1,
        boardIds: [1, 6]
        linkUrl: "#"
        imageUrl: "#"  
      },
      3: {
        id: 3,
        boardIds: [2]
        linkUrl: "#"
        imageUrl: "#"  
      },
      5: {
        id: 5,
        boardId: [3, 9]
        linkUrl: "#"
        imageUrl: "#"
      },
    }
    pinJoins: {
      1: {
        id: 1,
        pinnerId: 1
        boardId: 1
        description: Some really recipes I want to try
      },
      2: {
        id: 2,
        pinnerId: 2
        boardId: 2
        description: Awesome picture from Child of Light
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    boardForm: ["Missing required value"],
    pinForm: ["Missing required value"]
  },
  session: { currentUserId: 2 }
}