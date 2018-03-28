Thoughts:
get
* check gundb
* Fire API calls for all missing data
* Put all returned data into gundb
* return relevant data

set
* check gundb if diff 
  * set gundb
  * add to postList
  * onIdle(5000,1000).then(APIsync(postList))

```
function onIdle (itime, failAfter) {
  return new Promise(function (resolve, reject) {
    var trys = 0
    var onIdleTest = function() {
      var t = performance.now()
      setTimeout(function(){ 
        if (failAfter && trys++ > failAfter) {
          reject()
        }
        if (Math.round(performance.now() - t) === Math.round(itime)) {
          resolve()
        } else {
          onIdleTest()
        }
      }, itime)
    }
    onIdleTest()
  })
}
onIdle(5000,1000).then(APIsync)
```

```
var gun = Gun()

getter = query => {
  return new Promise(function (resolve, reject) {
    query.split(".").reduce((db,val) => {
      return db.get(val)
    }, gun).val(data => {
      if (data === undefined) { 
debugger
        // fetch data
        data = "demo data not fetched : " + query
        // save all data returned
        query.split(".").reduce((db,val) => {
          return db.get(val)
        }, gun).put(data)
      }
      // if (time to update) {  
        
      // }
      resolve(data)
    })
  })
}
setter = (query, valueToSet) => {
  var oldValue
  var newValue
  return getter(query).then(data => {
    oldValue = data
  }).then( _ => {
    return query.split(".").reduce((db,val) => {
      return db.get(val)
    }, gun).put(valueToSet)
  }).then( _ => {
    return getter(query).then(data => {
      newValue = data
    })
  }).then( _ => {
    if (JSON.stringify(newValue) !== JSON.stringify(oldValue)) {
      // add to postList
      console.log("push to server", newValue)
    } else {
      console.log("Do not push", newValue)
    }
  }).then( _ => {
    return newValue
  })
}

setter('marcus',{
  name: "Marcus",
  email: "marcus@kano.me",
})
var russell = {name: "Russell", is: "Full stack butterfly"}
var marcus = {boss: russell}
russell.slave = marcus

setter('marcus.is',"making a cache")
// partial updates merge with existing data!
setter('marcus', marcus)

getter("marcus.boss")
getter("marcus.boss.slave.boss.is")
getter("marcus.boss.slave.is")
```