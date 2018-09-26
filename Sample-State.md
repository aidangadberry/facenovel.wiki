```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'agadberr@gmail.com',
        fname: 'Aidan',
        lname: 'Gadberry',
        userUrl: 'aidangadberry',
        birthday: '10/26/1995',
        sex: 'M'
      },
      2: {
        id: 2,
        email: 'sjosefovic0@yahoo.com',
        fname: 'Sarah',
        lname: 'Josefovic',
        userUrl: 'sjosefovic',
        birthday: '5/16/1998',
        sex: 'F'
      },
      3: {
        id: 3,
        email: 'billston1@pacbell.net',
        fname: 'Blayne',
        lname: 'Illston',
        birthday: '7/22/1992',
        sex: 'M'
      }
    },
    userUrls: {
      'aidangadberry': 1,
      'sjosefovic': 2
    },
    friends: {
      1: {
        id: 1,
        requestingId: 1,
        requestedId: 2,
        accepted: false
      },
      2: {
        id: 2,
        requestingId: 3,
        requestedId: 1,
        accepted: true
      },
      3: {
        id: 3,
        requestingId: 2,
        requestedId: 3,
        accepted: true
      }
    },
    posts: {
      1: {
        id: 1,
        authorId: 2,
        recipientId: 2,
        body: 'Sometimes it is better to just walk away from things and go back to them later when you’re in a better frame of mind.'
      },
      2: {
        id: 2,
        authorId: 3,
        recipientId: 1
        body: 'Everyone was busy, so I went to the movie alone.'
      },
      3: {
        id: 3,
        authorId: 1,
        recipientId: 1,
        body: 'Writing a list of random sentences is harder than I initially thought it would be'
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 3,
        postId: 1
      },
      2: {
        id: 2,
        userId: 2,
        postId: 1
      },
      3: {
        id: 3,
        userId: 1,
        postId: 3
      },
    },
    photos: {
      1: {
        id: 1,
        imageUrl: 'http://instagram.com/196x132.png/5fa2dd/ffffff',
        authorId: 2,
        caption: 'Check out this sweet cat pic'
      },
      2: {
        id: 2,
        imageUrl: 'http://pinterest.com/210x123.png/Qxcd87/as8js',
        authorId: 1,
      }
    },
    comments: {
      1: {
        id: 1,
        authorId: 1,
        postId: 2,
        body: 'Damn dude I was free. What movie did you see?'
      },
      2: {
        id: 2,
        authorId: 3,
        postId: 1,
        body: 'That is so inspirational'
      }
    }
  },
  ui: {

  },
  session: {
    currentUserId: 1,
    sessionToken: 'Opfwuwm27BR1trzp'
  },
  errors: {
    login: 'Invalid username/password combo'
  }
}
```
