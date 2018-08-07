Component Structure:

* `Root`
  * `App`
    * `NavBar`
    * (main component)

The following routes will determine what gets displayed in the main component:

* `/` (when logged in)
  * `LeftNavigationContainer`
  * `NewsFeed`
  * `ChatSidebar`

* `/` (when logged out)
  * `LoginNavBar`
  * `SignupForm`

* `/:userUrl`
  * `UsersContainer`
    * `CoverPhoto`
    * `ProfilePicture`
    * `UserNavigation`
    * `TimelineComponent`

* `/:userUrl/about`
  * `AboutComponent`

* `/:userUrl/friends`
  * `FriendsComponent`

* `/:userUrl/photos`
  * `PhotosComponent`
