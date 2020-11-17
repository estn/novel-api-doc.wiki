
## Media数据结构

* **响应示例**

    ```json
    {
        "id":37,
        "createTime":1605596972000,
        "updateTime":1605596972000,
        "positionId":4,
        "targetId":47,
        "targetType":"VIDEO",
        "sequence":0,
        "targetName":"Joji & Jackson Wang - Walking ft. Swae Lee & Major Lazer (Official Video)",
        "thumbnails":[
            {
                "type":"DEFAULT",
                "url":"https://i.ytimg.com/vi/pz1ztvu77FM/default.jpg",
                "width":120,
                "height":90
            },
            {
                "type":"HIGH",
                "url":"https://i.ytimg.com/vi/pz1ztvu77FM/hqdefault.jpg",
                "width":480,
                "height":360
            },
            {
                "type":"MAXRES",
                "url":"https://i.ytimg.com/vi/pz1ztvu77FM/maxresdefault.jpg",
                "width":1280,
                "height":720
            },
            {
                "type":"MEDIUM",
                "url":"https://i.ytimg.com/vi/pz1ztvu77FM/mqdefault.jpg",
                "width":320,
                "height":180
            },
            {
                "type":"STANDARD",
                "url":"https://i.ytimg.com/vi/pz1ztvu77FM/sddefault.jpg",
                "width":640,
                "height":480
            }
        ],
        "youtubeVideoId":"pz1ztvu77FM"
    }
    ```

* **响应参数**

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | id   |Long|   | 关系ID |
    | positionId   |Long|   | 版位ID(版位列表时返回本字段) |
    | playlistId   |Long|   | 播放列表ID(播放列表时返回本字段) |
    | singerId   |Long|   | 歌手ID(歌手列表时返回本字段) |
    | targetId   |Long|   | 目标ID(可能是歌手ID、播放列表ID、视频ID) |
    | targetType   |String|   | 版位类型 <ul><li>VIDEO 视频</li><li>PLAYLIST 播放列表</li><li>SINGER 歌手</li></ul> |
    | targetName   |String|   | 名称标题 |
    | youtubeVideoId   |String|   | 当targetType=VIDEO时返回YouTube视频侧ID |
    | thumbnails   |String|   | 封面图集(一般现在DEFAULT展示,其他的类型可能没有)|
    





