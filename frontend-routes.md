# Frontend Routes 

Components are organized as follows:

* Root
    * App
        * NavBar
        * (main component goes here)
        * Footer

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/` 
    * `splash`
* `/login` 
    * `sessionForm`
* `/signup`
    * `sessionForm` 
* `/browse-users`
    * `UserIndex`
        * `UserIndexItem`
* `/channels`
    * `ChannelIndex`
        * `ChannelIndexItem`
* `/channels/:id`
    * `messageIndex` 
        * `MessageIndexItem`
        * `messageForm` 
* `/channels/:id/user-profile/:id`
    * `messageIndex` 
        * `MessageIndexItem`
        * `messageForm` 
    * `UserShow`
