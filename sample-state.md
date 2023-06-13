```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: 'Hi Mumblr'
        content: "this is my first blog posts",
        authorId: 11,
      },
      2: {
        id: 2,
        title:"I'm about to finish AA and"
        content: "App Academy is the best",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "getting used to Mumblr"
        content: "this is my second posts",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        userName: "baby_yoda",  
        email: "yoda@gmail.com",
        firstName: "yoda",
        lastName: "baby"
      },
      25: {
        id: 25,
        userName: "new_coder",
        email: "coder@gmail.com",
        firstName: "cod",
        lastName: "er"
      }
    },
    follows: {
        1:{
            id: 1,
            userId: 25,
            followerIdd: 11
        }
    }
    likes: {
        1: {
           id: 1, 
           userId: 25,
           postIdd: 1 
        }
    }
  ,
  reblogs: {
    1: {
        id: 1,
        rebloogerIdd: 25,
        postId: 1
    }
  }
  ,
  comments: {
    1: {
        id: 1,
        commenterId: 25,
        postId: 1,
        content: "Welcome to Mumblr"
    }
    }
  },
  errors: {
    login: ["Invalid username/password"]
  },
  ui: {
    loading: true/false,
    modal: true/false
  }
 ,
  session: { currentUserId: 25 }
}