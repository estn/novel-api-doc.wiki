## :tiger: 章节内容

* **功能说明**     
    - 章节内容  

* **URL：** https://IP:PORT/novel-user-api/v1/novel/chapter

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | siteId     |Long|  | 站点ID |
    | novelId     |Long|  | 小说ID|
    | chapterNo     |Long|  | 章节ID|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":"“醒醒。”一座公园的草地上，一位穿着巡察者制服的女子用手拍打着"
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |String|   | 章节内容 |
