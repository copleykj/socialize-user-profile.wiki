```javascript
Meteor.publish("profileFor", function(userIdOrUsername) {
  check(userIdOrUsername, String);
  return Profile.collection.find({$or:[{userId:userIdOrUsername}, {username:userIdOrUsername}]});
});
```