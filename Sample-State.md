```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'agadberr@gmail.com',
        fname: 'Aidan',
        lname: 'Gadberry',
        user_url: 'aidangadberry',
        birthday: '10/26/1995',
        sex: 'M'
        password_digest: '$2a$10$D4CTTA6s4',
        session_token: 'Opfwuwm27BR1trzp',
      },
      2: {
        id: 2,
        user_url: 'sjosefovic'
        fname: 'Sarah',
        lname: 'Josefovic',
        email: 'sjosefovic0@yahoo.com',
        birthday: '5/16/1998',
        sex: 'F',
        password_digest: '0f6db7346ecfa426',
        session_token: '2613e5c7a403baf4'
      },
      3: {
        id: 3,
        fname: 'Blayne',
        lname: 'Illston',
        email: 'billston1@pacbell.net',
        birthday: '7/22/1992',
        sex: 'M',
        password_digest: '2Ze6mbuFrrLFj8Hj',
        session_token: '30JQMU5tncs4Bdp3'
      }
    },
    friends: {
      1: {
        id: 1,
        requesting_id: 1,
        receiving_id: 2,
        accepted: false
      },
      2: {
        id: 2,
        requesting_id: 3,
        receiving_id: 1,
        accepted: true
      },
      3: {
        id: 3,
        requesting_id: 2,
        receiving_id: 3,
        accepted: true
      }
    },
    posts: {
      1: {
        id: 1,
        author_id: 2,
        body: 'Sometimes it is better to just walk away from things and go back to them later when you’re in a better frame of mind.'
      },
      2: {
        id: 2,
        author_id: 3,
        body: 'Everyone was busy, so I went to the movie alone.'
      },
      3: {
        id: 3,
        author_id: 1,
        body: 'Writing a list of random sentences is harder than I initially thought it would be'
      }
    },
    likes: {
      1: {
        id: 1,
        user_id: 3,
        post_id: 1
      },
      2: {
        id: 2,
        user_id: 2,
        post_id: 1
      },
      3: {
        id: 3,
        user_id: 1,
        post_id: 3
      },
    },
    photos: {
      1: {
        id: 1,
        image_url: 'http://instagram.com/196x132.png/5fa2dd/ffffff',
        author_id: 2,
        caption: 'Check out this sweet cat pic'
      },
      2: {
        id: 2,
        image_url: 'http://pinterest.com/210x123.png/Qxcd87/as8js',
        author_id: 1,
      }
    },
    comments: {
      1: {
        id: 1,
        author_id: 1,
        post_id: 2,
        body: 'Damn dude I was free. What movie did you see?'
      },
      2: {
        id: 2,
        author_id: 3,
        post_id: 1,
        body: 'That is so inspirational'
      }
    }
  },
  ui: {
    
  },
  session: {
    current_user_id: 1,
    session_token: 'Opfwuwm27BR1trzp'
  },
  errors: {
    login: 'Invalid username/password combo'
  }
}
```
