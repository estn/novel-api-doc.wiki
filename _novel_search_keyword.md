## :tiger: 搜索关键字列表

* **功能说明**     
    - 搜索关键字列表  

* **URL：** https://IP:PORT/novel-user-api/v1/search/keyword

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            "爱情",
            "玄幻",
            "大唐"
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |List\<String>|   | 搜索关键字列表 |
    
