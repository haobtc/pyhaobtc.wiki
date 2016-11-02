# Welcome to the pyhaobtc wiki!

### 1. Redirect users to request [HaoBTC](https://haobtc.com/) access

``` 
GET https://haobtc.com/auth/oauth/authorize/?state=your-state&response_type=code&client_id=your-client-id
```

Parameters

| Name            | Type     |  Description |
| --------------- | -------- | -------------|
| client_id       | string   | Required     | 
| response_type   | string   | Required, value is always 'code' | 
| redirect_uri    | string   | optional, you must register in [OAuth Manage](https://haobtc.com/auth/oauth/settings/applications/)|
| state           | string   | optional, unguessable random string | 
| scope           | string   | optional    | 


### 2. [HaoBTC](https://haobtc.com/)  redirects back to your site 

Response 

```
 your_callback_address?code=code&state=step1-state-value&redirect_uri=your-redirect-uri

```

#### code will be expired after 10 minutes and only can be used once!


### 3. use the code to access the API

```
POST https://haobtc.com/auth/oauth/get_token/

```

Parameters

| Name            | Type     |  Description |
| --------------- | -------- | -------------|
| client_id       | string   | Required     | 
| client_secret   | string   | Required     |
| code            | string   | Required     | 
| redirect_uri    | string   | optional, you must register in [OAuth Manage](https://haobtc.com/auth/oauth/settings/applications/)|
| state           | string   | optional    | 

response 

```python
{
   'ok': true,
   'code': 0, 
   'access_token' : your_access_token,
   'expires_in': access_token_expired_time # be expired after 7 days 
}
```

if some errors happen, will be responded:

```python
{
   'ok': false, 
   'code': code_number,
   'msg': error_message
}
```

### 4. Use the access token to access the user's profile

```
GET  https://haobtc.com/api/v1/user/profile/?access_token=your-access-token-from-step3
```
response 

```python
{
    user_info: {
        provider: "haobtc",
        uuid: user-uuid",
        raw_info: {
            address: user-address
        }
    },
    code: 0,
    ok: true
}
```

if some errors happen, will be responded:

```python
{
   'ok': false, 
   'code': code_number,
   'msg': error_message
}
```





