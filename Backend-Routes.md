## Users
* GET /users/all
* POST /auth/signup
* PUT /users/:userId
* DELETE /users/:userId

## Discs
* GET /discs
* GET /discs/:discId
* POST /discs/new
* PUT /discs/:discId
* DELETE /discs/:discId

## Bags
* GET /bags
* GET /bags/:bagId
* POST /bags/new
* PUT /bags/:bagId
* DELETE /bags/:bagId

## BaggedDiscs
* GET bagged_discs/:discId
* GET /bags/:bagId/bagged_discs
* POST /bags/:bagId/discs/:discId/bagged_disc/new
* DELETE /bagged_discs/:discId
* PUT /bagged_discs/:discId

## Courses
* GET /courses
* GET /courses/:courseId
* POST /courses/new
* PUT /courses/:courseId
* DELETE /courses/:courseId

