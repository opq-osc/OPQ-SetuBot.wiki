### API地址

http://api.yuban10703.xyz:2333/setu_v4

请求方式:**get**

api的代码:https://github.com/yuban10703/Pixiv_download_to_mongodb/tree/master/api

数据库地址:https://github.com/laosepi/setu



| 字段  | 类型          | 说明                       |
| ----- | ------------- | -------------------------- |
| tag   | array[string] | 可以传入多个tag            |
| num   | integer       | 数量,最大10                |
| level | integer       | 0:普通,1:性感,2:色情,3:all |

**返回值**

| 字段名 | 数据类型 | 说明 |
| ------ | -------- | ---- |
| code | int  | 200为正常,404表示图库中没有,500表示炸了,和http状态码一样 |
| count | int  | data内的数据数量 |
| data | array | setu列表 |

**data:**


| 字段名 | 数据类型 | 说明 |
| ------ | -------- | ---- |
| title | str  | 插画标题 |
| artwork | int  | 插画id |
| author | str  | 作者名字 |
| artist | int  | 作者id |
| page | int  | 插画的分p |
| tags | array | p站的tag |
| type | str  | 色图类型 |
| filename | str  | 文件名,用来拼凑url,或者本地转base64用        |
| original | str  | p站链接 |
| large | str  | p站链接 |
| medium | str  | p站链接 |
| square_medium | str  | p站链接 |





