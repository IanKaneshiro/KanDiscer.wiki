## Users
GET /users
POST /users/new
PUT /users/:userId
DELETE /users/:userId

## Discs
GET /discs
GET /discs/:discId
POST /discs/new
PUT /discs/:discId
DELETE /discs/:discId

## Bags
GET /bags
GET /bags/:bagId
POST /bags/new
PUT /bags/:bagId
DELETE /bags/:bagId

## BaggedDiscs
GET /bags/:bagId/discs/:discId
POST /bags/:bagId/discs/:discId
DELETE /bags/:bagId/discs/:discId
PUT /bags/:bagId/discs/:discId

## Courses
GET /courses
POST /courses/new
PUT /courses/:courseId
DELETE /courses/:courseId