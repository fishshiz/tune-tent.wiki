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
  * BioItem (only displayed if bio given by user via edit form)
  * GenreItem (only displayed if genre given by user via edit form)
  * SocialLinkContainer
    * SocialLinkItem (only displayed if link given by user via edit form)
  * AlbumContainer
    * AlbumItem (only displayed if album given by user via upload form)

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