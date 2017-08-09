## Helper  API ##

- - -

### Overview ###

 * Modules:
    * helper

 * Domain
   * [x.x1.com]()

 * Protocol
   * https

 * Version
    * Current: v1
 
 * Base URI
 
    | ENV | Base URI | Comment |
|---|---|---|
|  Product  |  [http://x.x1.com/v1/helper/api.php?c=helper]()  |   | 
|  Test  |  [http://test.x.x1.com/v1/helper/api.php?c=helper]()  |   | 
|  Dev  |  [http://dev.x.x1.com/v1/helper/api.php?c=helper]()  |  Only for developing team  | 
 

 * Change Log
  * 1. 2015/10/08 Add vaccinetime param in getList API
  * 2. 2015/12/17 Add getAdvert API
  * 3. 2015/12/17 Add grow,supply,and recipe href
  * 4. 2015/12/28 Modify Pro Admin URI (http--> https,v1/helper/index.php-->v1/helper/yard/index.php)
  * 5. 2015/12/32 Modify Test & DEV Admin URI (http--> https,v1/helper/index.php-->v1/helper/yard/index.php)
- - -

#### Return Data Format ####

 * Format 

    | Object | Field | Type | Required | Value |
|---|---|---|---|---|
|  status  |  code           |  int        |   Y   |  Return code.See API code message spec.  | 
|             |  message     |  string   |   Y   |  Return message  | 
|  data    |  ${object}     |  object   |   -   |  Return data. See the following API return spec.  | 

 * Example
    ~~~
{
    "status": {
        "code": int,
        "message": string       
    },
   "data":  ...
}
~~~

- - -

### 1.Helper ###

 - - -

#### 1.1 Get catalog list(getcatalog) ####

 * Notes: Get catalog list
 * Path: $BASE_URI&a=getcatalog
 * Method: GET
 * Parameters: 

| Name | Data Type | Value or Limited | Description  |
| --- | --- | --- | --- |
|uid     |int          |  -  |This parameter is required if air cleaner catalog need to be returned. |
|device_type| int | -| device type. Default is 172 which means air cleaner.|

* Return example:
  * success

    ~~~
{
    "status": {
        "code": 200,
        "message": "request success"
    },
    "data": [
        {
            "catid": "33",
            "catname": "房产",
            "image": "",
            "listorder": "0"
        },
        {
            "catid": "17",
            "catname": "疫苗检疫",
            "image": "uploadfiles/image/201503/1.jpg",
            "listorder": "3"
        },
        {
            "catid": "20",
            "catname": "发育成长",
            "image": "",
            "listorder": "1"
        },
        {
            "catid": "21",
            "catname": "日常护理",
            "image": "",
            "listorder": "2"
        },
        {
            "catid": "22",
            "catname": "辅食营养",
            "image": "",
            "listorder": "4"
        },
        {
            "catid": "23",
            "catname": "大事件",
            "image": "",
            "listorder": "5"
        },
        {
            "catid": "24",
            "catname": "综合知识",
            "image": "uploadfiles/image/201503/2.jpg",
            "listorder": "6"
        },
        {
            "catid": "25",
            "catname": "命理分析",
            "image": "",
            "listorder": "7"
        }
    ]
}
~~~

  * data 

    | Name | Data Type     | Description    |
|---|---|---|---|
| catid |  int  |  category id  | 
| catname | string  | category name | 
| image |  string  | category image  | 
| listorder | int          | list order of category | 

- - -

#### 1.2 Get child catalog (getchildcatalog) ####

 * Notes: Get child catalog by catig.
 * Path: $BASE_URI&a=getchildcatalog
 * Method: GET
 * Parameters:

    | Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| catid | int(required)  |   -   | parent catid | 

 * Return example:
   * success

    ~~~
{
    "status": {
        "code": 200,
        "message": "request success"
    },
    "data": [
        {
            "catid": "18",
            "catname": "疫苗",
            "image": "",
            "listorder": "0"
        },
        {
            "catid": "19",
            "catname": "体检",
            "image": "",
            "listorder": "0"
        }
    ]
}
~~~

   * data 

    | Name | Data Type     | Description    |
|---|---|---|
| catid |  int  |  child category id  | 
| catname | string  | child category name | 
| image |  string  | child category image  | 
| listorder | int          | list order of child category | 
 
- - -

#### 1.3 Get list  (getlist) ####

 * Notes: Get list by catid.
 * Path: $BASE_URI&a=getlist
 * Method: GET
 * Parameters:

    | Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| catid | int(required)  |   -   | category id or child category id | 
| page | int  | -  |   | 
| pagesize | int |  -  |   | 
| content_switch | int | 0=>display,1=>none | content field.default it will display. | 
| week | int | - | baby week | 
| month | int | - | baby month | 
| vaccinetime| int | - | baby day, in this case, the api returns data which vaccinetime not less than the given vaccinetime param value with vaccinetime asc order.| 
 * Return Example:
   * success

    ~~~
{
    "status": {
        "code": 200,
        "message": "request success"
    },
    "data": [
        {
            "id": "45",
            "catid": "18",
            "modelid": "7",
            "title": "黄恒",
            "thumb": "",
            "keywords": "",
            "description": "",
            "url": "/index.php?c=content&a=show&id=45",
            "listorder": "0",
            "status": "1",
            "hits": "0",
            "sysadd": "1",
            "userid": "0",
            "username": "admin",
            "inputtime": "1426062083",
            "updatetime": "1426062083",
            "content": "",
            "vaccinetime": "13",
            "vaccineattr": "a:2:{i:0;s:1:\"1\";i:1;s:1:\"2\";}",
             "tag": null
        },
        {
            "id": "44",
            "catid": "18",
            "modelid": "7",
            "title": "甲肝疫苗",
            "thumb": "",
            "keywords": "疫苗",
            "description": "",
            "url": "/index.php?c=content&a=show&id=44",
            "listorder": "0",
            "status": "1",
            "hits": "0",
            "sysadd": "1",
            "userid": "0",
            "username": "admin",
            "inputtime": "1426062061",
            "updatetime": "1426062061",
            "content": "",
            "vaccinetime": "12",
            "vaccineattr": "a:2:{i:0;s:1:\"1\";i:1;s:1:\"2\";}",
             "tag": null
        },
        {
            "id": "43",
            "catid": "18",
            "modelid": "7",
            "title": "流行性感冒",
            "thumb": "",
            "keywords": "",
            "description": "",
            "url": "/index.php?c=content&a=show&id=43",
            "listorder": "0",
            "status": "1",
            "hits": "0",
            "sysadd": "1",
            "userid": "0",
            "username": "admin",
            "inputtime": "1426062023",
            "updatetime": "1426062023",
            "content": "",
            "vaccinetime": "30",
            "vaccineattr": "a:2:{i:0;s:1:\"1\";i:1;s:1:\"2\";}",
             "tag": null
        },
        {
            "id": "42",
            "catid": "18",
            "modelid": "7",
            "title": "甲肝疫苗",
            "thumb": "",
            "keywords": "疫苗",
            "description": "",
            "url": "/index.php?c=content&a=show&id=42",
            "listorder": "0",
            "status": "1",
            "hits": "0",
            "sysadd": "1",
            "userid": "0",
            "username": "admin",
            "inputtime": "1426061492",
            "updatetime": "1426061492",
            "content": "",
            "vaccinetime": "11",
            "vaccineattr": "a:2:{i:0;s:1:\"1\";i:1;s:1:\"2\";}",
             "tag": null
        }
    ]
}
~~~

  * data 

    | Name | Data Type     | Description    |
|---|---|---|
| id |  int  |  content id  | 
| catid | int             | category id | 
| modelid | int  | model id | 
| title | string | title|
| thumb | string | thumb path | 
| keywords | string          |    | 
| description | string  |   | 
| url | string |   | 
| listorder | int |    | 
| status | int |   | 
| hits | int |   | 
| sysadd | int |   | 
| userid | int |   | 
| username | string |   | 
| inputtime | timestamp |   | 
| updatetime | timestamp |   | 
| content | string |   | 
| vaccinetime | int |  vaccine days  | 
| vaccineattr | string |  vaccine attr  | 
| tag | string |  tag  | 

- - -

#### 1.4 Get content (getcontent) ####

 * Notes: Get content by id.
 * Path: $BASE_URI&a=getcontent
 * Method: GET
 * Parameters:

    | Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| id  |  int   |   -   |   content id  | 

 * Return Example:
    ~~~
{
    "status": {
        "code": 200,
        "message": "request success"
    },
    "data": {
        "id": "17",
        "catid": "4",
        "modelid": "1",
        "title": "中国就越通过《越南海洋法》提出严正交涉",
        "thumb": "",
        "keywords": "越南,海洋法,中国",
        "description": "　2012年6月21日，外交部副部长张志军召见越南驻华大使阮文诗，就越南国会审议通过侵犯中国领土主权的《越南海洋法》向越方提出严正交涉。张志军指出，中国对西沙群岛、南沙群岛及其附近海域拥有无可争辩的主权，《...",
        "url": "/index.php?c=content&a=show&id=17",
        "listorder": "0",
        "status": "1",
        "hits": "0",
        "sysadd": "1",
        "userid": "0",
        "username": "admin",
        "inputtime": "1340301522",
        "updatetime": "1340301522",
        "tag":null
    }
}
~~~

  * data 

    | Name | Data Type     | Description    |
|---|---|---|
| id |  int  |  content id  | 
| catid | int             | category id | 
| modelid | int  | model id | 
| title | string | title|
| thumb | string | thumb path | 
| keywords | string          |    | 
| description | string  |   | 
| url | string |   | 
| listorder | int |    | 
| status | int |   | 
| hits | int |   | 
| sysadd | int |   | 
| userid | int |   | 
| username | string |   | 
| inputtime | timestamp |   | 
| updatetime | timestamp |   | 
| content | string |   | 
| tag | string |   | 

- - -

#### 1.5 Search (search) ####

 * Notes: Search content by keywords
 * Path: $BASE_URI&a=search
 * Method: GET
 * Parameters:

    | Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| kw |  string (required)   |   -   |   keywords  | 
| page |  int   |   -   |  default is 1  | 
| pagesize |  int  |  -  |  default is 10 | 

 * Return Example:

    ~~~
{
 {
    "status": {
        "code": 200,
        "message": "request success"
    },
    "data": [
        {
            "id": "10",
            "catid": "3",
            "modelid": "1",
            "title": "日本民主党前干事长小泽一郎称可能退党建新党",
            "thumb": "",
            "keywords": "日本,小泽一郎,干事长",
            "description": "当天下午，在约50名亲小泽派众议员召开的非公开集会上，小泽明确表示将追求最佳解决方案，如果未能实现，也有可能考虑组建新党。由于日本公共债务负担沉重，公债总额约为国内生产总值的两倍。为减轻债务压力，野田内...",
            "url": "/index.php?c=content&a=show&id=10",
            "listorder": "0",
            "status": "1",
            "hits": "0",
            "sysadd": "1",
            "userid": "0",
            "username": "admin",
            "inputtime": "1340301368",
            "updatetime": "1340301368"
        }
    ]
}
~~~

- - -

#### 1.6 Get Constellation(getconstellation) ####

 * Notes: Get constellation by baby solar birthday and blood type.
 * Path: $BASE_URI&a=getconstellation
 * Method: GET
 * Parameters:

    | Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| birthday | string(required)  |  Year should be between 1952 and 2050   | baby birthday.e.g 2015-3-23 | 
| bloodtype | string(required) | (A|B|AB|O) |  blood type   | 
 * Return Example:
   * success

    ~~~
{
    "status": {
        "code": 200,
        "message": "request success"
    },
    "data": {
        "zodiac": {
            "id": "97",
            "catid": "83",
            "modelid": "15",
            "title": "白羊座",
            "thumb": "",
            "keywords": "白羊座",
            "description": "3月21日-4月19日</h1>白羊座的人乐观活泼、敢做敢当，干劲十足，属于剑及履及的行动派，是急行侠、探险家。但有时显得没有耐性，冲动易怒，太过冒险。...",
            "url": "/v1/helper/index.php?c=content&a=show&id=97",
            "listorder": "0",
            "status": "1",
            "hits": "0",
            "sysadd": "1",
            "userid": "0",
            "username": "admin",
            "inputtime": "1426927322",
            "updatetime": "1426927322",
            "content": "<h1 style=\"font-size:32px;color:#DB447F;font-family:微软雅黑, 黑体;background-color:#FFFFFF;\">\r\n\t3月21日-4月19日\r\n</h1>\r\n<p style=\"color:#515151;font-family:宋体, Verdana, Geneva, Arial, Helvetica, sans-serif;font-size:14px;background-color:#FFFFFF;\">\r\n\t白羊座的人乐观活泼、敢做敢当，干劲十足，属于剑及履及的行动派，是急行侠、探险家。但有时显得没有耐性，冲动易怒，太过冒险。\r\n</p>",
            "zodiac": "3",
            "startdate": "985104000",
            "enddate": "987609600"
        },
        "animal": {
            "id": "116",
            "catid": "85",
            "modelid": "17",
            "title": "羊",
            "thumb": "",
            "keywords": "",
            "description": "属羊的命运</h1>属羊的出生年份属羊的年份：1943年/1955年/1967年/1979年/1991年/2003年。卜易居生肖查询说明：精确的十二生肖年份查询，并不是以农历春节为分界，更不是以阳历的元旦为分界，而是以二十四节气中的立...",
            "url": "/v1/helper/index.php?c=content&a=show&id=116",
            "listorder": "0",
            "status": "1",
            "hits": "0",
            "sysadd": "1",
            "userid": "0",
            "username": "admin",
            "inputtime": "1426928269",
            "updatetime": "1427163800",
            "content": "<div class=\"lanmu\" style=\"padding:12px 22px 0px;color:#111111;font-family:宋体, 'Arial Narrow';font-size:14px;\">\r\n\t<div class=\"title\">\r\n\t\t<h1 style=\"color:#000000;font-size:22px;\">\r\n\t\t\t属羊的命运\r\n\t\t</h1>\r\n\t</div>\r\n\t<div class=\"ad\" style=\"font-weight:800;\">\r\n\t</div>\r\n</div>\r\n<div class=\"dots_x\" style=\"padding:0px 8px;margin:0px auto;color:#111111;font-family:宋体, 'Arial Narrow';font-size:14px;\">\r\n</div>\r\n<div class=\"list\" style=\"padding:8px;margin:0px auto;color:#111111;font-family:宋体, 'Arial Narrow';font-size:14px;\">\r\n\t<div class=\"title\" style=\"color:#003366;font-weight:800;\">\r\n\t\t<a href=\"http://www.buyiju.com/shengxiao/12sx/333.html\">属羊的出生年份</a> \r\n\t</div>\r\n\t<div class=\"info\" style=\"font-size:12px;color:#666666;\">\r\n\t\t属羊的年份：1943年/1955年/1967年/1979年/1991年/2003年。卜易居生肖查询说明：精确的十二生肖年份查询，并不是以农历春节为分界，更不是以阳历的元旦为分界，而是以二十四节气中的立春为分界点，因为从阴阳五行的学说来讲，立春才是一年的开始。立春大约在每年的2月4日或5日。比如：1991年属羊，但是在1991年2月4日之前，仍然属马，而到1992年2月4日之前，也是属羊的。 属羊的年份……\r\n\t</div>\r\n</div>\r\n<div class=\"list\" style=\"padding:8px;margin:0px auto;color:#111111;font-family:宋体, 'Arial Narrow';font-size:14px;\">\r\n\t<div class=\"title\" style=\"color:#003366;font-weight:800;\">\r\n\t\t<a href=\"http://www.buyiju.com/shengxiao/12sx/661.html\" target=\"_blank\">属羊人2015年运势</a> \r\n\t</div>\r\n\t<div class=\"info\" style=\"font-size:12px;color:#666666;\">\r\n\t\t属羊的年份：1943年/1955年/1967年/1979年/1991年/2003年。羊年本命年，也是犯太岁的生肖，易生变化，如迁移﹑转职﹑感情不稳等，犯太岁在运程上不一定以凶论，但是心情会出现问题，应注意调整心态。又犯太岁之年易有手脚损伤，亦可以献血﹑洗牙化解。本命年犯太岁，也是一年较为注意的事情……\r\n\t</div>\r\n</div>",
            "animal": "8",
            "lunarday": "2015-02-04"
        },
        "bloodtype": {
            "id": "95",
            "catid": "84",
            "modelid": "16",
            "title": "AB型",
            "thumb": "",
            "keywords": "",
            "description": "",
            "url": "/v1/helper/index.php?c=content&a=show&id=95",
            "listorder": "0",
            "status": "1",
            "hits": "0",
            "sysadd": "1",
            "userid": "0",
            "username": "admin",
            "inputtime": "1426927206",
            "updatetime": "1426927206",
            "content": "",
            "bloodtype": "AB"
        }
    }
}
~~~

  * data 

    | Name | Data Type     | Description    |
|---|---|---|
| id |  int  |  content id  | 
| catid | int             | category id | 
| modelid | int  | model id | 
| title | string | title | 
| thumb | string | thumb path | 
| keywords | string          |    | 
| description | string  |   | 
| url | string |   | 
| listorder | int |    | 
| status | int |   | 
| hits | int |   | 
| sysadd | int |   | 
| userid | int |   | 
| username | string |   | 
| inputtime | timestamp |   | 
| updatetime | timestamp |   | 
| content | string |   | 
| zodiac | int  | zodiac type. See [wiki:.#ZodiacTypeDefinition Zodiac Type Definition] spec. | 
| startdate | timestamp | start date,its basic year is 2001   | 
| enddate | timestamp |  end date,its basic year is 2001  | 
| anima | int  |  animal type. See [wiki:.#AnimalTypeDefinition Animal Type Definition] spec. | 
| lunarday |  string  |  lunar day worked out by solar birthday  | 
| bloodtype |  string  |  blood type.A,B,AB,O   | 

- - -

#### 1.7 Update hits(hits) ####

 * Notes: Update hits.
 * Path: $BASE_URI&a=hits
 * Method: GET
 * Parameters:

    | Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| id | int(required)  |  -   | content id | 

 * Return Example:
   * success

    ~~~
{
    "status": {
        "code": 200,
        "message": "request success"
    },
    "data": {
        "id": 121,
        "hits": 670
    }
}
~~~

  * data 

    | Name | Data Type     | Description    |
|---|---|---|
| id |  int  |  content id  |
| hits |  int  |  visitors number of this content |


- - -

#### 1.8 Get advert list  (getadvert) ####

 * Notes: Get advert list.
 * Path: $BASE_URI&a=getadvert
 * Method: GET
 
 * Return Example:
   * success

    ~~~
{
    "status": {
        "code": 200,
        "message": "request success"
    },
    "data": [
        {
            "id": "1166",
            "catid": "152",
            "title": "天使安心保障计划宣传页面",
            "images": "http://oss.aliyuncs.com/qiwo-dev/188064566e3d102defc.jpg.thumb.640x316.jpg",
            "url": "angel",
            "type": 100
        },
        {
            "id": "1167",
            "catid": "152",
            "title": "电话医生宣传页面",
            "images": "http://oss.aliyuncs.com/qiwo-dev/198262566e3ce6306d2.jpg.thumb.640x316.jpg",
            "url": "phone doctor",
            "type": 101
        },
        {
            "id": "1172",
            "catid": "153",
            "title": "网页2",
            "images": "http://oss.aliyuncs.com/x-dev/188064566e3d102defc.jpg.thumb.640x316.jpg",
            "url": "www.x.net",
            "type": 0
        },
        {
            "id": "1171",
            "catid": "153",
            "title": "网页跳转",
            "images": "http://oss.aliyuncs.com/x-dev/198262566e3ce6306d2.jpg.thumb.640x316.jpg",
            "url": "www.x.net",
            "type": 0
        }
    ]
}
~~~

  * data 

    | Name | Data Type     | Description    |
|---|---|---|
| id |  int  |  content id  | 
| catid | int             | category id | 
| title | string | title|
| images| string | image path | 
| url | string | href  | 
| type | int | 10X-->inner href, 0-->outer href|

- - -
### Zodiac Type Definition ###

| Type | Description  |
|---|---|
|  1  | 水瓶座 | 
| 2 | 双鱼座 | 
| 3 | 白羊座 | 
| 4 | 金牛座 | 
| 5 | 双子座 | 
| 6 | 巨蟹座 | 
| 7 | 狮子座 | 
| 8 | 处女座 | 
| 9 | 天秤座 | 
| 10 | 天蝎座 | 
| 11 | 射手座 | 
| 12 | 魔羯座 | 

- - -

### Animal Type Definition ###

| Type | Description  |
|---|---|
| 1  | 鼠 | 
| 2 | 牛 | 
| 3 | 虎 | 
| 4  | 兔 | 
| 5 | 龙 | 
| 6 | 蛇 | 
| 7 | 马 | 
| 8 | 羊 | 
| 9 | 猴 | 
| 10 | 鸡 | 
| 11 | 狗 | 
| 12 | 猪 | 

---
---

### 2.Href ###
---
#### 2.1 grow (&c=grow&a=index) 成长贴士####

 * Notes: grow href.
 * Path: $BASE_URI&c=grow&a=index&uid=10000034&entity_id=96&token=sess::3eb16f771fd0c8bd606dbce436fa11bf
 * Method: GET
 * Parameters:

| Name | Data Type     | Description    |
|---|---|---|
| uid |  int  |  user id  | 
| entity_id| int | baby id | 
| token| string | user login token|

#### 2.2 supply (&c=supply&a=index) 育儿知识####

 * Notes: supply href.
 * Path: $BASE_URI&c=supply&a=index&uid=10000034&entity_id=96&token=sess::3eb16f771fd0c8bd606dbce436fa11bf
 * Method: GET
 * Parameters:

| Name | Data Type     | Description    |
|---|---|---|
| uid |  int  |  user id  | 
| entity_id| int | baby id | 
| token| string | user login token|

#### 2.3 recipe(&c=recipe&a=index) 营养膳食####

 * Notes: recipe href.
 * Path: $BASE_URI&c=recipe&a=index&uid=10000034&entity_id=96&token=sess::3eb16f771fd0c8bd606dbce436fa11bf
 * Method: GET
 * Parameters:

| Name | Data Type     | Description    |
|---|---|---|
| uid |  int  |  user id  | 
| entity_id| int | baby id | 
| token| string | user login token|