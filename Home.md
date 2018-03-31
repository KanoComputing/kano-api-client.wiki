Thoughts:
get
* check gundb  ✔
* Fire API calls for all missing data
* Put all returned data into gundb
* return relevant data  ✔

set
* check gundb if diff  ✔
  * set gundb  ✔
  * add to postList
  * onIdle(5000,1000).then(API.sync(postList))