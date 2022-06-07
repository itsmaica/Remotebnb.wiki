![Screen Shot 2022-06-06 at 5 15 53 PM](https://user-images.githubusercontent.com/66566925/172269947-5addeff4-2c18-447b-b31e-f3ba65bcee9d.png)

```
Table Users {
  id int [pk, increment]
  fullName varchar [not null]
  userName varchar [not null]
  email varchar [not null, unique]
  hashedPassword varchar [not null]
  createdAt timestamp
  updatedAt timestamp
}

Ref: Users.id < Spots.userId
Ref: Users.id < Reviews.userId

Table Spots {
  id int [pk, increment]
  description text [not null]
  beds int
  baths int
  userId int 
  address varchar [not null]
  city varchar [not null]
  state varchar [not null]
  country varchar [not null]
  name varchar [not null]
  price decimal [not null]
  image varchar [not null]
  createdAt timestamp
  updatedAt timestamp
}

Ref: Spots.id < Reviews.spotId

Table Reviews {
  id int [pk, increment]
  userId int [not null]
  spotId int [not null]
  review text [not null]
  rating int
  createdAt timestamp
  updatedAt timestamp
}

Table SavedSpots {
  userId int
  spotId int
}

Ref: Users.id < SavedSpots.userId
Ref: Spots.id < SavedSpots.spotId
```