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

* `/:user_url`
  * `UsersContainer`
    * `CoverPhoto`
    * `ProfilePicture`
    * `UserNavigation`
    * `TimelineComponent`

* `/:user_url/about`
  * `AboutComponent`

* `/:user_url/friends`
  * `FriendsComponent`

* `/:user_url/photos`
  * `PhotosComponent`
