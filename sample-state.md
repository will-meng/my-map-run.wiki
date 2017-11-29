# Sample State

```js
{
  entities: {
    workouts: {
      1: {
        id: 1,
        name: "Em after work",
        date: 2017/10/31,
        description: "I was out of breathe the whole time :(",
      	route_id: 1,
      	duration: 1258,
      	comment_ids: [],
        commenter_ids: []
      },
      2: {
        id: 2,
        name: "PH 4mi sprint",
        date: 2017/11/8,
      	description: "EZ PZ",
      	route_id: 2,
      	duration: 1769,
      	commentIds: [33, 64]
      }
    },
    routes: {
      1: {
        id: 1,
        name: "embarcadero loop",
      	description: "short easy loop from work",
      	distance: 2.67,
      	waypoints: 'yhmeFfodjVnDQXtLXvLD~A~CF`ILn',
        polyline: 'NfHZpL~CO|H]CR?rEDvIBl@Hv@`@',
        bounds: '{"south":37.7541629,"west":-122.48468029999998,"north":37.786898,"east":-122.4153637}'
      },
      2: {
        id: 2,
        name: "Potrero Hill out and back",
	distance: 4.03,
        coordinates: [{lat1, lng1}, {lat2, lng2}]
      }
    },
    users: {
      11: {
        id: 9,
        email: "worldchamp@gmail.com",
      	fname: "John",
      	lname: "Doe",
        workoutIds: [],
        routeIds: []
      },
      23: {
        id: 31,
        email: "sprintmaster@yahoo.com",
        img_url: "https://www.somesite.com/1234.jpg"
      	fname: "Jane",
      	lname: "Doe",
        workoutIds: [],
        routeIds: []
      },
      42: {
        id: 42,
        email: "slow1@hotmail.com",
        img_url: "https://www.somesite.com/12345.jpg"
      	fname: "Johnny",
      	lname: "Doe",
        workoutIds: [],
        routeIds: []	
      }
    },
    comments: {
      33: {
        id: 33,
        body: "Awesome job! Keep it up!",
        author_id: 23
      },
      64: {
        id: 64,
        body: "Thanks, I always try to stay ahead of you"
        author_id: 42
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    workoutForm: ["Distance cannot be blank"]
  },
  session: {
    currentUser: {
      id: 42,
      fname: "Johnny",
      lname: "Doe",
      img_url: "https://www.somesite.com/12345.jpg",
      friend_ids: [11],
      requested_ids: [],
      pending_ids: [23],
      searchIds: []
    }
  }
}
```