
## Media数据结构

* **响应示例**

    ```json
    {
        "id":129,
        "channelId":7,
        "channelName":"媒体库-首页",
        "targetId":31,
        "targetType":"VIDEO",
        "sequence":0,
        "title":"Suboi Live on ASIA RISING FOREVER",
        "description":"Suboi performing",
        "thumbnails":[
            {
                "type":"DEFAULT",
                "url":"https://i.ytimg.com/vi/A5fxwVGfcoQ/default.jpg",
                "width":120,
                "height":90
            },
            {
                "type":"HIGH",
                "url":"https://i.ytimg.com/vi/A5fxwVGfcoQ/hqdefault.jpg",
                "width":480,
                "height":360
            },
            {
                "type":"MAXRES",
                "url":"https://i.ytimg.com/vi/A5fxwVGfcoQ/maxresdefault.jpg",
                "width":1280,
                "height":720
            },
            {
                "type":"MEDIUM",
                "url":"https://i.ytimg.com/vi/A5fxwVGfcoQ/mqdefault.jpg",
                "width":320,
                "height":180
            },
            {
                "type":"STANDARD",
                "url":"https://i.ytimg.com/vi/A5fxwVGfcoQ/sddefault.jpg",
                "width":640,
                "height":480
            }
        ],
        "duration":370,
        "publishedAt":1589810404000,
        "viewCount":27816,
        "likeCount":1309,
        "favoriteCount":0,
        "commentCount":88,
        "videoCount":0
    }
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | id   |Long|   | 媒体资源ID |
    | channelId   |Long|   | 频道ID |
    | channelName   |String|   | 频道名称 |
    | targetId   |Long|   | 目标ID(根据targetType来决定是videoId还是playlistId) |
    | targetType   |String|   | 目标类型<ul><li>VIDEO 视频</li><li>PLAYLIST 播放列表</li></ul> |
    | title   |String|   | 标题 |
    | description   |String|   | 描述 |
    | thumbnails   |List\<Thumbnail\>|   | 封面图集 |
    |  **视频返回**  ||   |  |
    | duration   |Long| Y  | 最后章节的ID |
    | publishedAt   |Long| Y  | 最后章节标题 |
    | viewCount   |Long|  Y |观看数  |
    | likeCount   |Long|  Y | 点赞数 |
    | favoriteCount   |Long|Y   | 收藏数 |
    | commentCount   |Long| Y  |  评论数|
    |   **播放列表返回** ||   |  |
    | videoCount   |Long|   Y| 视频数|

* **响应参数-Thumbnail**
* 
    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | type   |String|   | 缩略图类型 |
    | url   |URL|   | 资源地址 |
    | width   |Integer|   | 宽度 |
    | height   |Integer|   | 高度 |



