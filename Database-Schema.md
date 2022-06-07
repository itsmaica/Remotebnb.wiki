![RemoteBnB](https://user-images.githubusercontent.com/66566925/172332555-ab2f0c67-a8b8-4ab4-a863-8cf532e23e22.png)

```
Table Users {
  id int [pk, increment]
  profilePic varchar 
  firstName varchar [not null]
  lastName varchar [not null]
  userName varchar [not null]
  email varchar [not null, unique]
  reviews text 
  hashedPassword varchar [not null]
  createdAt timestamp
  updatedAt timestamp
}

Ref: Users.id < Spots.userId
Ref: Users.id < Reviews.userId

Table Spots {
  id int [pk, increment]
  userId int 
  name varchar [not null]
  description text [not null]
  guests int [not null]
  beds int [not null]
  baths int [not null]
  address varchar [not null]
  city varchar [not null]
  state varchar [not null]
  country varchar [not null]
  price decimal [not null]
  image varchar [not null]
  createdAt timestamp
  updatedAt timestamp
}
Ref: Spots.id < Reviews.spotId

//Join Table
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