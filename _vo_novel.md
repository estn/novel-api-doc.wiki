
## Novel数据结构

* **响应示例**

    ```json
    {
        "name":"网游之剧毒",
        "siteId":1,
        "categoryId":5,
        "categoryName":"网游小说",
        "author":"黑乎乎的老妖",
        "description":"这是一个意外地被捧为高手的胖子，为了保持所谓的高手形象，不得不开始装逼的故事…………………………继《网游之最强房东》后，本人的第二本书，欢迎收藏养肥。另：对本书主角不喜，请勿入，谢谢",
        "cover":"https://www.zwdu.com/files/article/image/7/7600/7600s.jpg",
        "ending":true,
        "lastUpdateTime":1346428517000,
        "lastChapterIndex":686,
        "lastChapterName":"完本感言（请看看）",
        "status":"PENDING",
        "novelId":44
    }
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | name   |String|   | 名称 |
    | siteId   |Long|   | 站点ID |
    | categoryId   |Long|   | 分类ID |
    | categoryName   |String|   | 分类 |
    | author   |String|   | 作者 |
    | description   |String|   | 简介 |
    | cover   |URL|   | 封面 |
    | ending   |Boolean|   | 是否完结 |
    | lastUpdateTime   |Long|   | 最后更新时间 |
    | lastChapterIndex   |Long|   | 最后章节的ID |
    | lastChapterName   |String|   | 最后章节标题 |
    | status   |String|   | 小说状态(不用关心)<ul><li>PENDING 处理中</li><li>OFFLINE 已下线</li><li>ONLINE 已上线</li></ul> |
    | novelId   |Long|   | 小说ID |





