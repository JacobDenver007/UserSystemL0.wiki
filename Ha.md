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

下面的接口需要在Header中添加token，如下：
WX20180828-161534@2x.png

#### 4.1 注销用户
> 请求方式：POST  
> [suspenduser](#) 

#### 4.2 请求参数
|字段       |字段类型       |字段说明
|------------|-----------|-----------
|username       |string        |用户名
|opcode       |int64        |操作符，0代表恢复，1代表注销
```json  
{
  "username": "string",
  "opcode": 1
}
```

#### 5.1 修改用户名
> 请求方式：POST  
> [resetusername](#) 

#### 5.2 请求参数
|字段       |字段类型       |字段说明
|------------|-----------|-----------
|oldusername       |string        |旧用户名
|newusername       |string        |新用户名
```json  
{
  "oldusername": "string",
  "newusername": "string"
}
```

#### 6.1 修改用户密码
> 请求方式：POST  
> [resetuserpwd](#) 

#### 6.2 请求参数
|字段       |字段类型       |字段说明
|------------|-----------|-----------
|username       |string        |用户名
|oldpwd       |string        |旧密码
|newpwd       |string        |新密码
```json  
{
  "username": "string",
  "oldpwd": "string",
  "newpwd": "string"
}
```

#### 7.1 修改用户手机号
> 请求方式：POST  
> [resetuserphone](#) 

#### 7.2 请求参数
|字段       |字段类型       |字段说明
|------------|-----------|-----------
|username       |string        |用户名
|oldphonenum       |string        |旧手机号
|newphonenum       |string        |新手机号
|verificationcode       |string        |验证码
```json  
{
  "username": "string",
  "oldphonenum": "string",
  "newphonenum": "string",
  "verificationcode": "string"
}
```