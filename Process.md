## https://sde-restaurant-rec-pws.herokuapp.com/process

  `GET /quotes`  Returns a restaurant related quote with author from internal method.

Success Response:

Code: `200`
Content: Academe, n.:Success in life is to eat what you like and let the food fight it out inside. (Mark Twain)

---

  `POST /user/registration` `[firstname, lastname, email, birthyear]` Saves input data if user is not yet in the database.

Success Response:

Code: `200`
Content: 
If registered, 
```
"User is already registered"
```
else creates new user and returns
```
"New user is registered"
```
---
  `GET /user/id`  `[firstname, lastname, email, birthyear]` Returns id of given user.

Success Response:

Code: `200`
Content: 11

---

  `GET /recommendation`  `[userId, city]` Returns 5 recommended restaurants.

Success Response:

Code: `200`
Content: 
```json
[ {
  "itemId" : "231",
  "address" : "Viale XXI Aprile,19,Bologna,Roma 00162",
  "city" : "Roma",
  "name" : "Momart",
  "rating" : "4.4",
  "topic" : "Pizza,Burger,Italian"
}, {
  "itemId" : "229",
  "address" : "Vicolo del Bologna,45/46,Trastevere,Roma 00153",
  "city" : "Roma",
  "name" : "Dar Poeta",
  "rating" : "4.7",
  "topic" : "Pizza"
}, {
  "itemId" : "228",
  "address" : "Piazza Carlo Forlanini,10,Gianicolense,Roma 00151",
  "city" : "Roma",
  "name" : "Mò Mò Republic",
  "rating" : "4.3",
  "topic" : "Pizza,Italian"
}, {
  "itemId" : "227",
  "address" : "Via Borgognona,43-46,Spagna,Roma 187",
  "city" : "Roma",
  "name" : "Ginger",
  "rating" : "4.5",
  "topic" : "Healthy Food,Cafe,Italian"
}, {
  "itemId" : "233",
  "address" : "Via Tripolitania,4,Quartiere Africano,Roma 00199",
  "city" : "Roma",
  "name" : "Dolce",
  "rating" : "4.4",
  "topic" : "Cafe,Burger,Desserts,Italian"
} ]

```

---

  `POST /user/id`  `[itemId, userId, rating] ` Saves item as user preference and adds rating.

Success Response:

Code: `200`
Content: 31