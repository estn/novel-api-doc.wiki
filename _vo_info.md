
## SearchInfo数据结构

* **响应示例**

    ```json
    {
        "siteId":2,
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
    ```

* **响应参数**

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
    | siteId   |Long|   | 站点ID |




