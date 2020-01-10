## :tiger: 推荐列表

* **功能说明**     
    - 推荐小说  

* **URL：** https://IP:PORT/novel-user-api/v1/recommend/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数** 
  
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "records":[
                {
                    "name":"极品太子爷",
                    "siteId":1,
                    "categoryId":3,
                    "categoryName":"都市小说",
                    "author":"浮沉",
                    "description":"唐生，官宦子弟，重生回到17岁那年拾缺补憾，重塑家族辉煌！如何当一个低调的官二代？最重要的是让父亲这个官一代仕途稳健，青云直上。那一世因缘际会所错过的少女，这一世要呵护她一生；那一世嫌弃自己没前途和钱途的女人，这一世要让她悔恨交集！“儿子，你爸是书记，你要低调啊！”“老妈，我已经很低调了。”“砸了人家的大奔，这是低调？”“这个……是失手了！”【级5oo大群：1o74487o3（本群是VIp书友群，谢绝非订阅书友）】",
                    "cover":"https://www.zwdu.com/files/article/image/7/7601/7601s.jpg",
                    "ending":true,
                    "lastUpdateTime":1423771467000,
                    "lastChapterIndex":1574,
                    "lastChapterName":"第一章 惊悚",
                    "status":"ONLINE",
                    "novelId":45
                }
            ],
            "total":2,
            "size":1,
            "current":1,
            "pages":2
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | records   |List<[Novel](_vo_novel)>|   | 小说详情列表 |


