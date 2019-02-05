### 登录接口
> Path

POST /user/login.do

> Parameter

username, password

> Response
- On Success

```json
{
"status": 0,
"msg": "登录成功",
"data":{
"id": 22,
"username": "crazykid",
"password": "",
"email": "i@crazykid.moe",
"phone": "13800138000",
"question": "我是问题",
"answer": "我是答案",
"role": 0,
"createTime": "2019-02-05T09:57:29.000+0000",
"updateTime": "2019-02-05T10:24:02.000+0000"
}
```

- On Fail
```json
{
"status": 1,
"msg": "密码错误"
}
```

### 登出接口
> Path

GET /user/logout.do

> Parameter

none

> Response
```json
{
"status": 0
}
```

### 注册接口
> Path

POST /user/register.do

> Parameter

username, password, email, phone, question, answer

> Response
- On Success
```json
{
"status": 0
"msg": "注册成功"
}
```
- On Fail
```json
{
"status": 1,
"msg": "用户名已存在"
}
```
```json
{
"status": 1,
"msg": "email已存在"
}
```

### 登录状态下的重置密码接口
> Path

POST user/reset_password.do

> Parameter

passwordOld, passwordNew

> Response
- On Success
```json
{
"status": 0,
"msg": "密码重置成功"
}
```
- On Fail
```json
{
"status": 1,
"msg": "用户未登录"
}
```
```json
{
"status": 1,
"msg": "旧密码错误"
}
```

### 验证用户名/邮箱是否存在的接口
> Path

GET /user/check_valid.do

> Parameter

str, type (type为username或email)

> Response
- On Success (即：不存在)
```json
{
"status": 0,
"data": "校验成功"
}
```
- On Fail
```json
{
"status": 1,
"msg": "用户名已存在"
}
```
```json
{
"status": 1,
"msg": "email已存在"
}
```

### 获取当前登录用户信息的接口
> Path

GET /user/get_information.do (这个如果用户未登录则返回status=10 即 让前端强制跳转到登录页面)

GET /user/get_user_info.do (这个如果用户未登录则仅仅返回错误信息)

> Parameter

none

> Response
- On Success
```json
{
"status": 0,
"data":{
"id": 22,
"username": "crazykid",
"password": null,
"email": "new@email.com",
"phone": "13111111111",
"question": "新问题",
"answer": "新答案",
"role": 0,
"createTime": "2019-02-05T09:57:29.000+0000",
"updateTime": "2019-02-05T11:41:30.000+0000"
}
}
```
- On Fail
```json
{
"status": 10,
"msg": "未登录,需要强制登录"
}
```

### 更新用户个人信息 接口
> Path

POST /user/update_information.do

> Parameter

email, phone, question, answer

> Response
- On Success
```json
{
"status": 0,
"msg": "更新个人信息成功",
"data":{
"id": 22,
"username": "crazykid",
"password": null,
"email": "i@crazykid.moe",
"phone": "13111111111",
"question": "新问题",
"answer": "新答案",
"role": 0,
"createTime": null,
"updateTime": null
}
```
- On Fail
```json
{
"status": 1,
"msg": "用户未登录"
}
```

### 获取用户的忘记密码重置密码问题的接口
> Path

GET /user/forget_get_question.do

> Parameter

username

> Response
- On Success
```json
{
"status": 0,
"data": "这是问题"
}
```
- On Fail
```json
{
"status": 1,
"msg": "用户不存在"
}
```

### 检查忘记密码重置密码的问题答案是否正确的接口
> Path

POST /user/forget_check_answer.do

> Parameter

username, question, answer

> Response
- On Success
```json
{
"status": 0,
"data": "2c33997f-31e7-4fbc-aa01-914e021152bb" //token，在接下来重置密码会用到
}
```
- On Fail
```json
{
"status": 1,
"msg": "问题答案错误"
}

### 忘记密码重置密码的接口
> Path

POST /user/forget_reset_password.do

> Parameter

username, passwordNew, forgetToken

> Response
- On Success
```json
{
"status": 0,
"msg": "密码修改成功"
}
```
- On Fail
```json
{
"status": 1,
"msg": "token错误"
}
```
```json
{
"status": 1,
"msg": "token无效或者过期"
}
```
