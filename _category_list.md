## :tiger: 小说分类列表

* **功能说明**     
    - 小说分类列表  

* **URL：** https://IP:PORT/novel-app-api/v1/category/list

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数：**  无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "name":"综合类型",
                "categoryId":14
            },
            {
                "name":"女生专区",
                "categoryId":13
            },
            {
                "name":"恐怖悬疑",
                "categoryId":11
            },
            {
                "name":"游戏竞技",
                "categoryId":8
            },
            {
                "name":"军事科幻",
                "categoryId":7
            },
            {
                "name":"历史穿越",
                "categoryId":6
            },
            {
                "name":"都市言情",
                "categoryId":5
            },
            {
                "name":"武侠修真",
                "categoryId":4
            },
            {
                "name":"玄幻魔法",
                "categoryId":2
            },
            {
                "name":"奇幻频道",
                "categoryId":1
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | name   |String|   | 分类名称 |
    | categoryId   |Long|   | 分类ID |
