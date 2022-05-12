```js
{
  entities: {
    messages: {
      1: {
        id: 1,
        body: "how do I use the button",
        userId: 11,
      },
      2: {
        id: 2,
        body: "sup",
        userId: 25,
        repliedToId: 1
      },
      3: {
        id: 3,
        body: "I've never seen a pencil sharpener launch itself into space before",
        userId: 11,
        channelId: 1
      }
    },
    users: {
      11: {
        id: 11,
        username: "HeyWhatsUpGuysItsScarceHere",       
      },
      25: {
        id: 25,
        username: "ThereAreSpidersUnderMySkin",
        imgUrl: "https://i.natgeofe.com/n/76aea853-00cf-41f4-a618-3a1b0ff2afb4/spiders_07_3x4.jpg"
      }
    },
    servers: {
        1: { 
             id: 1,
             ownerId: 1,
             name: 'higuys'
        }
    },
    channels: {
        1: { 
             id: 1,
             serverId: 1,
             title: 'general'
        }
    },
    reactions: {
        1: {
           id: 1, 
           userId: 2,
           postId: 1,
           type: 'thumbs_up'
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Message body cannot be blank"],
  },
  session: { currentUserId: 25 }
}