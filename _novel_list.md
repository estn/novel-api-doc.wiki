## :tiger: 搜索小说

* **功能说明**     
    - 搜索小说  

* **URL：** https://IP:PORT/novel-app-api/v1/novel/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**

    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | keyword     |String|  | 搜索关键字|
    | categoryId     |Long|  | 小说分类ID|
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "data":{
            "records":[
                {
                    "name":"不灭武尊",
                    "author":"梁家三少",
                    "intro":"一门被视为垃圾的功法，一个被同门视作废人的修炼狂人，在得到一枚阴阳玉佩之后，一切将彻底改变。十倍修炼度，令古飞一再突破武道极限，千百年来已被人认定的铁律，被古飞一一打破！奇迹……古飞不相信奇迹，他相信的只有血和汗，在这个武道已经没落，真正的武道奥义已经失传的腾龙大6修炼界，且看古飞如何以武逆天，脚踏道术神通，拳打妖魔鬼怪，怀抱红颜绝色，成就不灭武尊！梁三的书群：群一：73546759(已满）；请加新群：11269273！76376881！梁三完本作品：《都市之古武风流》！！",
                    "postDate":"2019-11-26 20:19:57",
                    "cover":"http://muxue.org/public/cover/7a/9f/1f/7a9f1f41202f54ce188ed006fee9dee7.jpg",
                    "categoryName":"奇幻频道",
                    "isOver":0,
                    "lastUpdate":"2019-11-27 11:28:58",
                    "lastChapterId":5027,
                    "lastChapterName":"第五千一百七十章 不自量力就是找死",
                    "novelId":2923
                }
            ],
            "total":1,
            "size":10,
            "current":1,
            "pages":1
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | data   |[Pager](_vo_pager)|   | 分页数据 |


    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | name   |String|   | 名称 |
    | author   |String|   | 作者 |
    | intro   |String|   | 简介 |
    | postDate   |Date|   | 发布日期 |
    | cover   |URL|   | 封面 |
    | categoryName   |String|   | 分类 |
    | isOver   |Integer|   | 是否结束 |
    | lastUpdate   |Date|   | 最后更新时间 |
    | lastChapterId   |Long|   | 最后章节的ID |
    | lastChapterName   |String|   | 最后章节标题 |
    | novelId   |Long|   | 小说ID |


