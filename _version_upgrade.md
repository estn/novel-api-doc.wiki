## :tiger: 版本升级检查

* **功能说明**     
    - 版本升级检查  

* **URL：** https://IP:PORT/novel-user-api/v1/version/upgrage

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "upgrade":"NONE",
            "url":"http://muxue.org/1.apk"
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | upgrade   |String|   | <ul><li>NONE 无需更新</li><li>OPTIONAL 可选更新</li><li>FORCEFORCE 强制更新</li></ul> |
    | url   |String|   | 最新版本地址 |


