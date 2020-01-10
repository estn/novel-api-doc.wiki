## :tiger: 章节列表

* **功能说明**     
    - 章节列表  
    - 获取全部的章节信息

* **URL：** https://IP:PORT/novel-user-api/v1/novel/index

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | novelId     |Long|  | 小说ID|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "novelId":44,
                "index":1,
                "title":"第一章 悲情农场王子"
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | novelId   |Long|   | 小说ID |
    | index   |Long|   | 章节编号 |
    | title   |String|   | 名称 |
