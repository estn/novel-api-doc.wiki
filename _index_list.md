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
                "siteId":77,
                "novelId":41,
                "name":"第1章 重头再来",
                "time":"2019-11-25 20:03:58",
                "chapterNo":1
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | novelId   |Long|   | 小说ID |
    | name   |String|   | 名称 |
    | time   |Date|   | 最后更新时间 |
    | chapterNo   |Long|   | 章节编号 |
    | siteId   |Long|   | 站点ID |


