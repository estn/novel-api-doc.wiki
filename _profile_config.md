## :tiger: 获取APP配置信息

* **功能说明**     
    - 检查APP在googleplay状态 

* **URL：** https://IP:PORT/novel-user-api/v1/profile/config

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "appId":"xxc3ao1oom0xpg7m",
            "status":"ONLINE",
            "downloadUrl":"https://www.baidu.com/",
            "isGooglePlay":false
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | appId   |String|   | APPID |
    | status   |int|   | APP状态<ul><li>OFFLINE 下架状态</li><li>ONLINE 上架状态</li></ul> |
    | downloadUrl   |String|   | 下架状态时APP更新地址 |
    | isGooglePlay   |boolean|   | 是否为GP下载地址 |
    
