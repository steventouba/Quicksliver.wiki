```javascript
{
  entities: { 
    users: {
      byId: {
        1: {
          id: 1, 
          username: user1 
        },
        2: {
          id: 2, 
          username: user2 
        }
      }, 
    }
    messages: { 
      byId: { 
        1: {
          id: 1, 
          body: "....", 
          userId: 1, 
          createdAt: "2020-04-01 01:29:18" 
        },
        2: {
          id: 2, 
          body: "....", 
          userId: 2, 
          createdAt: "2020-04-01 01:30:00" 
        }
      }
    },
    channels: { 
      byId: { 
        1: {
          id: 1, 
          name: "....", 
          isPrivate: "true", 
          type: "0"
        }, 
        2: {
          id: 2, 
          name: "....", 
          isPrivate: "false", 
          type: "1"
        }
      }, 
      allIds: [1,2,3,4,5]
    }, 
    channelMemberships: { 
      byId: { 
        1: { 
          userId: 1, 
          channelId: 1, 
          isAdmin: "true"
        }, 
        2: { 
          userId: 2, 
          channelId: 2, 
          isAdmin: "true"
        }, 
      }
    }
  },
  session: { 
    currentUserId: 1
  },
  errors: { 
    login: ["incorrect username or password"], 
    channelForm: ["channel name must be unique", "channel name must not be blank"]
  }
}