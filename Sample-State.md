## Sample State

```js
{
  entities: {
       albums: {
         1: {
           id: 1,
           title: "the black album",
           album_img_url: "album.img.com"
         },
         2: {
           id: 2,
           title: "album 2",
           album_img_url: "album.img.com"
         },
         3: {
           id: 3,
           title: "rumours",
           album_img_url: "album.img.com"
         }
      },
    tracks: {
      1: {
        id: 1,
        title: "Track title",
        audio_file: track.mp3
      },
      2: {
        id: 2,
        title: "another track title",
        audio_file: track_ii.mp3
      },
    },
    users: {
      11: {
        id: 11,
        username: "happy camper",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
        bio: "We are happy camper, a band from ... blah, blah, blah...",
        soundcloud: null,
        twitter: null,
        facebook: "facebook.com/happycamper",
        web_url: "null"
      }
      23: {
        id: 23,
        username: "tunez",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg",
        soundcloud: null,
        twitter: null,
        facebook: null,
        web_url: "tunez.com"
      },
      25: {
        id: 25,
        username: "blue_tent",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg",
        bio: "This is a bio"
        soundcloud: "soundcloud.com/bluetent",
        twitter: "twitter.com/bluetent",
        facebook: "facebook.com/bluetent",
        web_url: "bluetent.com"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    session: []
  },
  session: {
    current_user: {
        id: 57,
        username: "happy_camper",
        img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
    }
  }
}
```