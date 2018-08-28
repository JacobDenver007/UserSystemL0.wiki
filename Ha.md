#### 1.1 发送验证码
> 请求方式：POST  
> [sendsms](#) 

#### 1.2 请求参数
|字段       |字段类型       |字段说明
|------------|-----------|-----------
|phonenum       |string        |手机号码
```json  
{
  "phonenum": "string"
}
```

#### 2.1 注册用户
> 请求方式：POST  
> [signup](#) 

#### 2.2 请求参数
|字段       |字段类型       |字段说明
|------------|-----------|-----------
|username       |string        |用户名
|pwd       |string        |密码
|phonenum       |string        |手机号码
|verificationcode       |string        |验证码
```json  
{
  "username": "string",
  "pwd": "string",
  "phonenum": "string",
  "verificationcode": "string"
}
```

#### 3.1 登录
> 请求方式：POST  
> [signin](#) 

#### 3.2 请求参数
|字段       |字段类型       |字段说明
|------------|-----------|-----------
|username       |string        |用户名
|pwd       |string        |密码
```json  
{
  "username": "string",
  "pwd": "string"
}
```
