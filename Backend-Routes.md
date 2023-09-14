## Users
* GET /users
* POST /users/new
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
* GET /bags/:bagId/discs/:discId
* GET /bags/:bagId/discs
* POST /bags/:bagId/discs/:discId
* DELETE /bags/:bagId/discs/:discId
* PUT /bags/:bagId/discs/:discId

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
