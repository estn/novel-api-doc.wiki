## :tiger: 章节内容

* **功能说明**     
    - 章节内容  

* **URL：** https://IP:PORT/novel-app-api/v1/novel/chapter

* **Authorization：** Y 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | novelId     |Long|  | 小说ID|
    | cursor     |Long| Y | 分页游标|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "records":[
                {
                    "novelId":11,
                    "name":"第二章 洛可可",
                    "time":"2019-11-24 17:00:02",
                    "content":"test",
                    "chapterNo":6
                }
            ],
            "nextCursor":6
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | novelId   |Long|   | 小说ID |
    | name   |String|   | 标题 |
    | time   |Date|   | 发布日期 |
    | content   |String|   | 章节内容 |
    | chapterNo   |Long|   | 章节编号 |

