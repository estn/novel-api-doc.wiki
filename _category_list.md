## :tiger: 小说分类列表

* **功能说明**     
    - 小说分类列表  

* **URL：** https://IP:PORT/novel-user-api/v1/category/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数：**  无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "name":"综合类型",
                "count":10,
                "categoryId":14
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | name   |String|   | 分类名称 |
    | categoryId   |Long|   | 分类ID |
    | count   |Integer|   | 小说数量 |
