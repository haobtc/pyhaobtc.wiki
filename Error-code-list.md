## 全局返回码说明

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
| 40016     | invalid_params 参数不合法 |
| 40017     | no records 未发现相关内容 |
| 40100     | 验证码发送异常，请稍后再试 |
| 40101     | 1分钟内无法再次发送验证码，请稍微再试 |
| 40400     | 没有权限 |







