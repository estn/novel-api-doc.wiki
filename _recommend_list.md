## :tiger: 推荐列表

* **功能说明**     
    - 推荐小说  

* **URL：** https://IP:PORT/novel-app-api/v1/recommend/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 无

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "name":"我有十个装备栏",
                "author":"只会敲键盘",
                "intro":"孟浪重生了，来到了一个妖邪黑祸横行的世界。索性自己带了十个装备栏。你杀了一个妖邪精魄+1你装备了铁剑:力量+1你装备了辟邪符:辟邪能力+1你消耗10精魄强化了辟邪符。辟邪能力+5你将铁剑与辟邪符融合生成新装备辟邪剑消耗100精魄。力量+10辟邪能力+10孟浪:说起来你可能不信，我不仅不怕妖邪，我还特别喜欢妖邪！",
                "postDate":"2019-11-24 16:59:12",
                "cover":"http://muxue.org/public/cover/5c/3b/51/5c3b51aa59e42b217b9e291c7540cc65.jpg",
                "isOver":0,
                "lastUpdate":"2019-11-24 16:59:13",
                "lastChapterId":22,
                "lastChapterName":"第二十二章：第一次装备融合",
                "novelId":2
            }
        ]
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |List<[SearchInfo](_vo_info)>|   | 小说详情列表 |


