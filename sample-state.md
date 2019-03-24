```{
  entities: {
    users: {
      1: {
        id: 1,
        boardIds: [1, 3, 4, 7, 9]
        pinsIds: [1, 2, 5, 6, 7, 10, 11 ... ]
        username: juneberry
        firstName: Juniper
        lastName: Moore
        location: Chicago
        photoUrl: "#"
      }
      2: {
        id: 2,
        boardIds: [2, 5, 6, 8]
        pinsIds: [3, 4, 8, 9, 12, 13, 14 ... ]
        username: theredkite
        firstName: Nora
        lastName:
        location: Germany
        photoUrl: "#"
      }
    },
    boards: {
      1: {
        id: 1,
        creatorId: 1
        pinsIds: [1, 2, 7, 11]
        name: Kitchen Fun
        description: Some really recipes I want to try
        isPublic: true
      },
      2: {
        id: 2,
        creatorId: 2
        pinsIds: [3, 4, 12, 13, 14]
        name: Video Games
        description: My favorite games
        isPublic: true
      },
      3: {
        id: 1,
        creatorId: 1
        pinsIds: [5, 6, 7, 11]
        name: Plants
        description: so green!
        isPublic: true
      },
    }
    pins: {
      1: {
        id: 1,
        boardId: 1
        pinnerId: 1
        title: recipe
        description: 
        linkUrl: "#"
        imageUrl: "#"  
      },
      3: {
        id: 3,
        boardId: 2
        pinnerId: 2
        title: Child of Light
        description: From a gorgeous video game
        linkUrl: "#"
        imageUrl: "#"  
      },
      5: {
        id: 5,
        boardId: 3
        pinnerId: 1
        title: Plant
        description: So green!
        linkUrl: "#"
        imageUrl: "#"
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