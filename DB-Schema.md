studylog URL: https://dbdiagram.io/d/628d72c0f040f104c18e4a9f

![스크린샷, 2022-05-25 11-08-29](https://user-images.githubusercontent.com/92367032/170164548-a1db1173-1b84-4a04-9907-82a8a6890293.png)

```
Table users as U {
  id int [pk, increment] // auto-increment
  userId varchar [not null]
  email varchar [not null]
  password varchar
  profile image
  createdAt timestamp [not null, default: `now()`]
  updatedAt timestamp [not null, default: `now()`]
}

Table token{
  id int [pk, increment] // auto-increment
  refreshToken varchar
  createdAt timestamp [not null, default: `now()`]
  updatedAt timestamp [not null, default: `now()`]
}

Table rooms {
  id int [pk, increment] // auto-increment
  title varchar [not null]
  entry tinyint [not null]
  content varchar [not null]
  createdAt timestamp [not null, default: `now()`]
  updatedAt timestamp [not null, default: `now()`]
}

Table logs {
  id int [pk, increment]
  mon int 
  tue int 
  wed int 
  thu int 
  fri int 
  sat int 
  sun int 
  totalTime int [not null]
  createdAt timestamp [not null, default: `now()`]
  updatedAt timestamp [not null, default: `now()`]
}

Table todos {
  id int [pk, increment]
  userId int [not null]
  type varchar [not null]
  content varchar
  createdAt timestamp [not null, default: `now()`]
  updatedAt timestamp [not null, default: `now()`]
}

Table chats {
  id int [pk, increment]
  userId int [not null]
  roomId int [not null]
  message varchar
  createdAt timestamp [not null, default: `now()`]
  updatedAt timestamp [not null, default: `now()`]
}

TABLE auth {
  id int [pk, increment]
  certNum varchar [not null]
  email varchar [not null]
  verification Boolean [not null, default: false]
  createdAt timestamp [not null, default: `now()`]
}

// Creating references
// You can also define relaionship separately
// > many-to-one; < one-to-many; - one-to-one

Ref: users.id < chats.userId
Ref: rooms.id < chats.roomId
Ref: users.id < todos.userId
Ref: users.id - logs.id
Ref: users.id - token.id
```