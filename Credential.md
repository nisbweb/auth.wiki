GET: check cred exists
``` bash
curl -i -X GET \
 'https://nisb-auth.herokuapp.com/credential?email=mridul.kepler%40gmail.com'
```

POST : Create creds (signup)
```bash
curl -i -X POST \
   -H "Content-Type:application/json" \
   -d \
'{
  "email" : "mridul.kepler@gmail.com",
  "password" : "mridul123"
}' \
 'https://nisb-auth.herokuapp.com/credential'
```

PUT: Change password
```bash
curl -i -X PUT \
   -H "Content-Type:application/json" \
   -d \
'{
  "email" : "mridul.kepler@gmail.com",
  "password" : "mridul123",
  "oldpassword" : "mridul1234"
}' \
 'https://nisb-auth.herokuapp.com/credential'
```