## Users
* GET /users
* POST /auth/sign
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
* POST /bags/:bagId/bagged_discs/:discId
* DELETE /bagged_discs/:discId
* PUT /bagged_discs/:discId

## Courses
* GET /courses
* GET /courses/:courseId
* POST /courses/new
* PUT /courses/:courseId
* DELETE /courses/:courseId

## Baskets
* GET /course/:courseId/baskets
* GET /course/:courseId/baskets/:basketId
* POST /course/:courseId/baskets/new
* PUT /course/:courseId/baskets/:basketId
* DELETE /course/:courseId/baskets/:basketId

## CourseImages 
* GET /course/:courseId/images
* GET /course/:courseId/images/:imageId
* POST /course/:courseId/images/new
* PUT /course/:courseId/images/:imageId
* DELETE /course/:courseId/images/:imageId
