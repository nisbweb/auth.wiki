GET: Request password reset token
```bash
curl -i -X GET \
 'https://nisb-auth.herokuapp.com/resetpassword?email=mridul.kepler%40gmail.com'
```

POST: enter token and change password
```bash
curl -i -X POST \
   -H "Content-Type:application/json" \
   -d \
'{
  "email":"mridul.kepler@gmail.com",
  "token":"545164",
  "password":"mridul123"
}' \
 'https://nisb-auth.herokuapp.com/resetpassword'
```