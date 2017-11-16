Sample State

```js
{
  entities: {
    albums: {
      1: {
        id: 1,
        title: "my awesome album",
        author_id: 11,
        album_img_url: "album.img.com"
      },
      2: {
        id: 2,
        title: "album 2",
        author_id: 11,
        album_img_url: "album.img.com"
      },
      3: {
        id: 3,
        title: "rumours",
        author_id: 11,
        album_img_url: "album.img.com"
      }
    },
    tracks: {
      1: {
        id: 1,
        title: "Track title",
        album_id: 2,
        track_order_id: 1,
        audio_file: track.mp3
      },
      2: {
        id: 2,
        title: "another track title",
        album_id: 3,
        track_order_id: 1,
        audio_file: track_ii.mp3
      },
    },
    users: {
      11: {
        id: 11,
        username: "happy_camper",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "tunez",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      25: {
        id: 25,
        username: "blue_tent",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    id: 57,
    username: "happy_camper",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}
```