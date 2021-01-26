# CDN操作

# 公共参数

* `请求参数`

|参数名|是否必须|参数类型|说明|
|:----:|:----:|:----:|:----:|
| time | 是 | long | 1970年后时间戳(秒)，与服务器时间相差60秒内
| sign | 是 | string | 签名内容，签名key使用游戏登录token


* `应答参数`  
  |参数名|是否必须|参数类型|说明|
  |:----:|:----:|:----:|:----:|
  | retCode | 是 | int | 返回码
  | retMsg | 否 | string | 错误提示内容
  | data | 否 | object | 返回内容


* `返回参数:retCode`
  
  |参数值|说明|
  |:----:|:----|
  | 1 | 成功
  | 0 | 失败
  |3|游戏ID不存在
  |104|请求时间非法
  |106|签名错误
  | -3 |参数错误
  | -2| 系统错误
  | -1| 未知错误

# 签名规则
- 所有请求参数按照参数名自然排序连接，且参数值使用url编码
- 参数值为空时不参与签名 
- 参数名与参数值使用`=`连接,参数值必须使用URL编码，且编码符号必须为大写如：(`/`=`%2F`)
- 参数之间使用`&`连接
- 参数字符串尾连接游戏登录token
- 签名字符串进行`MD5`加密后字符串小写

## 请求案例
- 请求地址 \
  `https://host//misc/cdn/game/refresh`
- 请求参数 \
    `gid=1&uid=3&id=abc&dir=http%3A%2F%2Fa.b.com%2Fclient%2Fupdate%2Fassetsid.txt` \
    (`http://a.b.com/client/update/assetsid.txt` 编码后 `http%3A%2F%2Fa.b.com%2Fclient%2Fupdate%2Fassetsid.txt`)
- 签名token \
    `test123`
- 签名字符串步骤
  * 添加当前系统时间戳
    ```
    //添加time=当前时间戳
    `gid=1&uid=3&id=abc&dir=http%3A%2F%2Fa.b.com%2Fclient%2Fupdate%2Fassetsid.txt&time=1611628437`
    ```
  * 对请求参数进行分组
    ```
      parames = [
        gid=1
        uid=3
        id=abc
        dir=http%3A%2F%2Fa.b.com%2Fclient%2Fupdate%2Fassetsid.txt
        time=1611628437
      ]
    ```
  * 对请求参数进行参数自然排序
    ```
      parames = [
          dir=http%3A%2F%2Fa.b.com%2Fclient%2Fupdate%2Fassetsid.txt
          gid=1
          id=abc
          time=1611628437
          uid=3
        ]
    ```
  * 签名字符串连接
    * 连接请求参数
      ```
      signStr = "dir=http%3A%2F%2Fa.b.com%2Fclient%2Fupdate%2Fassetsid.txt&gid=1&id=abc&time=1611628437&uid=3"
      ```
    * 追加签名token
      ```
      signStr = "dir=http%3A%2F%2Fa.b.com%2Fclient%2Fupdate%2Fassetsid.txt&gid=1&id=abc&time=1611628437&uid=3test123"
      ```
  * MD5加密
    ```
      sign = MD5("dir=http%3A%2F%2Fa.b.com%2Fclient%2Fupdate%2Fassetsid.txt&gid=1&id=abc&time=1611628437&uid=3test123")
      //sign=6615bdfc53c7b2675e04df8d01238316 
    ```
  * 拼接请求URL
    ```
    //请求URL
    url = "https://host//misc/cdn/game/refresh"
    //连接请求参数
    url = "https://host//misc/cdn/game/refresh?gid=1&uid=3&id=abc&dir=http%3A%2F%2Fa.b.com%2Fclient%2Fupdate%2Fassetsid.txt&time=1611628437"
    //连接签名结果
    url = "https://host//misc/cdn/game/refresh?gid=1&uid=3&id=abc&dir=http%3A%2F%2Fa.b.com%2Fclient%2Fupdate%2Fassetsid.txt&time=1611628437&sign=6615bdfc53c7b2675e04df8d01238316"
    //发起GET请求
    ......
    ```
  

# 游戏域名刷新

* 请求地址：`{domain}/misc/cdn/game/refresh` 
* 请求方法：GET、POST
    * 请求参数
    
    |参数名|是否必须|参数类型|说明|
    |:----:|:----:|:----:|:----:|
    | gid | 是 |int|游戏ID(提供接口时提供)
    | uid | 是 |int|CDN用户ID(提供接口时提供)
    | id | 否 |string|域名ID(提供接口时提供),刷新指定域名
    | dir | 否 |string|刷新目录(完整URL目录)

    * 返回data
    成功返回字符串:刷新任务ID
```
    {
        "retCode": 1,
        "data": "刷新任务ID"
    }
```

# 游戏域名刷新进度

* 请求地址：`{domain}/misc/cdn/game/refresh_percent`
* 请求方法：GET、POST
    * 请求参数

    |参数名|是否必须|参数类型|说明|
    |:----:|:----:|:----:|:----:|
    | gid | 是 |int|游戏ID(提供接口时提供)
    | uid | 是 |int|CDN用户ID(提供接口时提供)
    | id | 是 |string|域名刷新返回：刷新任务ID

    * 返回data
      成功返回数值:刷新百分比(x%)
```
    {
        "retCode": 1,
        "data": 100
    }
```

# 游戏域名预载

* 请求地址：`{domain}/misc/cdn/game/preload`
* 请求方法：GET、POST
    * 请求参数

    |参数名|是否必须|参数类型|说明|
    |:----:|:----:|:----:|:----:|
    | gid | 是 |int|游戏ID(提供接口时提供)
    | uid | 是 |int|CDN用户ID(提供接口时提供)
    | id | 否 |string|域名ID(提供接口时提供),刷新指定域名
    | url | 否 |string|刷新目录(完整URL目录)

    * 返回data
      成功返回字符串:预载任务ID
```
    {
        "retCode": 1,
        "data": "预载任务ID"
    }
```

# 游戏域名预载进度

* 请求地址：`{domain}/misc/cdn/game/preload_percent`
* 请求方法：GET、POST
    * 请求参数

    |参数名|是否必须|参数类型|说明|
    |:----:|:----:|:----:|:----:|
    | gid | 是 |int|游戏ID(提供接口时提供)
    | uid | 是 |int|CDN用户ID(提供接口时提供)
    | id | 是 |string|预载任务ID

    * 返回data
      成功返回数值:预载百分比(x%)
```
    {
        "retCode": 1,
        "data": 50
    }
```
