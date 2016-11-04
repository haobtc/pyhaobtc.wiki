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
| state           | string   | optional     | 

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
        username: user-username,
        fullname: user-fullname,
        address: user-btc-address
    },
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

### 5. Error code list

#### OAuth 全局返回码说明

| 返回码     | 返回说明   |
| ----------| -------- |
| ok        | true, 请求成功; false, 请求失败 |
| 0         | 请求成功  |
| 40001     | 缺少参数|
| 40002     | 非法client_id |
| 40003     | 请求地址未注册 |
| 40004     | 错误的 grant_type |
| 40005     | 错误的 response_type |
| 40006     | redirect_uri不匹配 |
| 40007     | client_secret不匹配 |
| 40008     | access_token 不存在或者已过期 |
| 40009     | authorization_code 不存在或已过期 |
| 40010     | refresh_token 不存在或已过期 |
| 40011     | invalid_user 用户不存在或者已被删除|
| 40012     | invalid_credencial 未授权|
| 40013     | invalid_request_scheme 错误的请求协议|
| 40014     | invalid_request_method 错误的请求方法|
| 40015     | oauth application blocked oauth 被禁用|





