## :tiger: 章节列表

* **功能说明**     
    - 章节列表  
    - 获取全部的章节信息

* **URL：** https://IP:PORT/novel-app-api/v1/novel/index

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
                "novelId":63,
                "name":"第1章：必须成为武者",
                "time":"2019-11-25 20:05:18",
                "chapterUrl":"http://127.0.0.1:20000/novel-app-api/v1/novel/chapter?id=1&chapterNo=1&novelId=63&siteId=77",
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
    | chapterUrl   |String|   | 章节详情URL |


