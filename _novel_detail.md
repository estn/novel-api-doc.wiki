## :tiger: 小说详情

* **功能说明**     
    - 小说详情 

* **URL：** https://IP:PORT/novel-user-api/v1/novel/details

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | novelIds     |String| Y | 多个ID使用","进行分割开|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":[
            {
                "siteId":71,
                "name":"花豹突击队",
                "author":"竹香书屋",
                "intro":"世代隐居山林的武术世家子弟万林携带"兽王"小花豹机缘巧合地参加了军队特战部队，并以他们为核心组建了花豹突击队。主人公一人一兽绝世的武功和奇异的兽能，统领山间猛兽解救战友于危难，与一切邪恶势力展开了一系列殊死搏斗。作品以细腻的描写手法彰显了以万林为代表的一批现代中国军人的风采，以拟人的手法描述了兽王小花豹统领狮狼虎豹奋勇杀敌的感人故事。书友群号：336093992",
                "postDate":1575212587000,
                "cover":"http://muxue.org/public/cover/23/21/71/2321719adba4f5a23f255fdd1ff24241.jpg",
                "categoryId":5,
                "categoryName":"都市言情",
                "isOver":0,
                "lastUpdate":1576444999000,
                "lastChapterId":4899,
                "lastChapterName":"第四千九百一十五章 告别天坑",
                "novelId":6
            },
            {
                "siteId":71,
                "name":"我是幕后大佬",
                "author":"一刀斩斩斩",
                "intro":"继承了阴间老祖遗产的陆无最近很愁。因为除了府君这个虚名，老祖不但什么都没有留下，甚至原本的下属也全部背叛，瓜分了本属于他的领地。在这种情况下，陆无依靠老祖研发的神器开始打造游戏服务器，引渡阳间玩家，制作主线任务、副本、剧情、npc等，依靠玩家的力量，开始了自己的征伐之路。",
                "postDate":1575212886000,
                "cover":"http://muxue.org/public/cover/a7/74/7a/a7747a3aa3c66dbebdee754770bba62d.jpg",
                "categoryId":7,
                "categoryName":"军事科幻",
                "isOver":0,
                "lastUpdate":1576593419000,
                "lastChapterId":317,
                "lastChapterName":"第758章 新的征战",
                "novelId":38
            }
        ]
    }

    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |List<[SearchInfo](_vo_info)>|   | 小说详情列表 |
    
