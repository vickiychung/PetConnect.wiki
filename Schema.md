# Mongo DB Schema

## `users`

```javascript
{
  "_id": {
    "$oid":"mongo_object_id"
  },
  "username": "potato",
  "email": "potato@gmail.com",
  "password": "password_digest",
  "zipcode": {
    "$numberInt": "94404"
  },
  "createdAt": {
    "$date": {
      "$numberLong": "1618858366244"
    }
  },
  "updatedAt": {
    "$date": {
      "$numberLong": "1618858366244"
    }
  },
  "__v": { 
    "$numberInt": "0"
  }
}
```

## `pets`

```javascript
{
  "_id": {
    "$oid": "607deb6e57cb476bb620cfde"
  },
  "species": "dog",
  "breed": "chihuahua/terrier",
  "gender": "male",
  "size": "small",
  "name": "Martin",
  "personality": "timid",
  "shelter": "Pets in Need",
  "shelterZip": {
    "$numberInt":"94063"
  },
  "age": {
    "$numberInt":"9"
  },
  "user": {
    "$oid":"607dd17e98e1bd180ef3c13b"
  },
  "createdAt": {
    "$date": {
      "$numberLong": "1618865006330"
    }
  },
  "updatedAt": {
    "$date": {
      "$numberLong": "1618865006330"
    }
  },
  "__v": {
    "$numberInt": "0"
  }
}
```