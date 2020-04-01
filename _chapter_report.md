## :tiger: 上报章节内容失败

* **功能说明**     
    - 上报章节内容失败.  只在三次失败的情况下才上报  

* **URL：** https://IP:PORT/novel-user-api/v1/novel/chapter/report

* **Authorization：** N 

* **请求方式：** POST  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | novelId     |Long|  | 小说ID|
    | index     |Long|  | 章节ID|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":true
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |Boolean|   |  |
