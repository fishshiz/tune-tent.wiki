React Component Hierarchy

Functional Component Hierarchy

 * Root
   * App
     * NavBar
       * Discover (Possibly make this a logo?)
       * Upload
       * Your Site (Possibly make this a prof pic?)
       * Logout
       * Search Bar
     * MainPage
     * Footer
       * Quote, Github, LinkedIn, my site links

Session Form
 * SessionFormContainer
    * SessionForm
    * Route- `/#/signup`
    * State- `errors.login`

Dashboard
  * AlbumIndexContainer
    * AlbumItem
    * TrackItem

User Page
  * ProfilePhoto
  * BioItem
  * GenreItem
  * SocialLinkContainer
    * SocialLinkItem (only displayed if link given by user via edit form)
  * AlbumContainer
    * AlbumItem

Album Page
  * AlbumInfoContainer
    * AlbumInfo
    * AlbumImage
  * TrackContainer
    * TrackItem

Album Form
  * AlbumFormContainer
    * TrackFormContainer
      * TrackItem
    * Add Track button
    * Submit Button

User Search
  * UserSearchIndexContainer
     * UserSearchIndex
        * UserSearchIndexItem