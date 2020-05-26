## :tiger: 检查APP状态

* **功能说明**     
    - 检查APP在googleplay状态 

* **URL：** https://IP:PORT/novel-user-api/v1/profile/status

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "status":0,
            "url":"https://www.baidu.com/"
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | status   |int|   | APP状态<ul><li>0 下架状态</li><li>1 上架状态</li></ul> |
    | url   |String|   | 下架状态时APP更新地址 |
    
