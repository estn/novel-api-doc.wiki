## :tiger: 搜索接口

* **功能说明**     
    - 搜索歌手或者视频

* **URL：** https://IP:PORT/media-app-api/v1/search/list

* **Authorization：** N 

* **请求方式：** GET  /  `HTTPS`

* **请求参数**
* 
    |   名称   |值类型 | 是否必须 | 描述          |
    | ------  | ------ | ------   | ------        |
    | keyword     |String|  |搜索关键字|
    | targetType     |String|  |搜索类型 <ul><li>VIDEO 视频</li><li>SINGER 歌手</li></ul>|
    | current     |Integer| Y | 分页参数|
    | size     |Integer| Y | 每页大小|

* **响应示例**

    ```json
    {
        "code":"ACK.0001",
        "msg":"succ",
        "data":{
            "records":[
                {
                    "targetId":26,
                    "targetType":"VIDEO",
                    "targetName":"Joji - SLOW DANCING IN THE DARK",
                    "thumbnails":[
                        {
                            "type":"DEFAULT",
                            "url":"https://i.ytimg.com/vi/K3Qzzggn--s/default.jpg",
                            "width":120,
                            "height":90
                        }
                    ],
                    "youtubeVideoId":"K3Qzzggn--s"
                }
            ],
            "total":3,
            "size":1,
            "current":1,
            "pages":3
        }
    }
    ```

* **响应参数**     

    |   名称       |值类型 | 是否为空 | 描述 |
    | ------    |------| ---       |------       |
    | targetId   |Long|   | 目标ID(可能是歌手ID、视频ID) |
    | targetType   |String|   | 版位类型 <ul><li>VIDEO 视频</li><li>PLAYLIST 播放列表</li><li>SINGER 歌手</li></ul> |
    | targetName   |String|   | 名称标题 |
    | youtubeVideoId   |String|   | 当targetType=VIDEO时返回YouTube视频侧ID |
    | thumbnails   |String|   | 封面图集(一般现在DEFAULT展示,其他的类型可能没有)|

    
