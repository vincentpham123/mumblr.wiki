```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: 'Hi Mumblr'
        body: "this is my first blog posts",
        authorId: 11,
      },
      2: {
        id: 2,
        title:"I'm about to finish AA and"
        body: "App Academy is the best",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "getting used to Mumblr"
        body: "this is my second posts",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "baby_yoda",  
        email: "yoda@gmail.com",
        first_name: "yoda",
        last_name: "baby"
      },
      25: {
        id: 25,
        username: "new_coder",
        email: "coder@gmail.com",
        first_name: "cod",
        last_name: "er"
      }
    },
    follows: {
        1:{
            id: 1,
            userId: 25,
            follower_id: 11
        }
    }
    likes: {
        1: {
           id: 1, 
           userId: 25,
           post_id: 1 
        }
    }
  },
  reblogs: {
    1: {
        id: 1,
        reblooger_id: 25,
        post_id: 1
    }
  },
  comments: {
    1: {
        id: 1,
        commenter_id: 25,
        post_id: 1,
        content: "Welcome to Mumblr",
        comment_id: null
    }
  }
 ,
  session: { currentUserId: 25 }
}