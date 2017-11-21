React Component Hierarchy

Functional Component Hierarchy

 * Root
   * App
     * NavBar
       * Discover, Upload, Your Site, Logout. (Possibly make Discover a logo, and Your Site a Prof pic?)
     * MainPage
     * Footer
       * Quote, Github, LinkedIn, my site links

Session Form
 * SessionFormContainer
    * SessionForm
    * Route- `/#/signin` and `/#/signup`
    * State- `errors.login`

Dashboard
  * AlbumIndexContainer
    * AlbumItem
    * TrackItem

User Page
  * ProfilePhoto
  * BioItem
  * GenreItem
  * AlbumContainer
    * AlbumItem

Album Page
  *TrackContainer
    *TrackItem

Track Form
   *TrackFormContainer

User Search
  *UserSearchIndexContainer
     *UserSearchIndex
        *UserSearchIndexItem