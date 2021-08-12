# Webhook

程序在运行过程中会触发一些事件，如果是支持 `webhook` 的事件，就会给所设置的 `webhook` 网络地址发送 POST 请求。

## 事件信息

事件信息字段：

- id
    
    事件的唯一 `uuid`

- date

    事件发生的日期时间

- type

    事件类型

- data

    事件相关数据，不同事件有所不同。

## 支持 Webhook 的事件和所发送的数据示例

- 开播

```json
{
  "id": "b9b9b1c6-fa9b-11eb-aa94-3413e859799c",
  "date": "2021-08-11 20:00:30.776160+08:00",
  "type": "LiveBeganEvent",
  "data": {
    "user_info": {
      "name": "HiiroVTuber",
      "gender": "保密",
      "face": "http://i1.hdslb.com/bfs/face/b18661b383e8b9bf26a27c0fffc2cc135b9bb45c.jpg",
      "uid": 508963009,
      "level": 6,
      "sign": "901 IQ, 不是 425KG 的 debu, cat！在学中文【直播是晚上8点，在动态通知】"
    },
    "room_info": {
      "uid": 508963009,
      "room_id": 21919321,
      "short_room_id": 0,
      "area_id": 371,
      "area_name": "虚拟主播",
      "parent_area_id": 9,
      "parent_area_name": "虚拟主播",
      "live_status": 1,
      "live_start_time": 1628683230,
      "online": 391467,
      "title": "猫看舌尖上的中国",
      "cover": "https://i0.hdslb.com/bfs/live/new_room_cover/b6b551cfa6db7bc3d392a50adef02144eeacbc70.jpg",
      "tags": "英语,VUP,VTUBER,HIIRO,VTB",
      "description": "<div id=\"Layer1\" style=\"position: absolute; width: 100%; background-color: snow; z-index: -1;\"><img src=\"https://i0.hdslb.com/bfs/album/246e28898975b312ad54e3a88b26d07e1d392da5.png\" width=\"100%\"></div>\n<div style=\"padding-right: 10%;\">\n<div style=\"padding-top: 10px;\">\n<p style=\"text-align: right;\"><a style=\"color: #ef7097; text-decoration: none;\" href=\"https://jq.qq.com/?_wv=1027&amp;k=FtS84Vxf\" target=\"_blank\"><span style=\"text-shadow: -1px 0 white, 0 1px white,1px 0 white,0 -1px white; font-size: 1.5em; font-weight: bold;\">加入舰长群请点击此处加入门卫处：1168079129</span></a></p>\n</div>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-size: 1.2em; font-weight: bold;\">欢迎来到Hiiro的直播间！弹幕互动请遵守以下规则：</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">政治、宗教、冲塔、人身攻击等言论 ×</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">在直播时进行无关话题的讨论 ×</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">不跟节奏不出警，不当弹幕请留给管理员处理 ✓</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">包容、和谐地与大家一起享受直播 ✓</span></p>\n</div>\n<div style=\"padding-left: 50%; padding-right: 8%;\"><hr style=\"height: 1px; background-color: #ff80a7; border-top: 1px solid white; border-bottom: 1px solid white;\"></div>\n<div style=\"padding-right: 10%;\">\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-size: 1.2em; font-weight: bold;\">直播日程表：</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周一、周四：休息</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周二：轻松的内容（画画、写字、杂谈等）</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周三、周五：游戏直播（单人或联动）</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周六：杂谈、棉花糖、唱歌</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周日：学中文、做试卷</span></p>\n</div>"
    }
  }
}
```

- 下播

```json
{
  "id": "b77468e1-fab2-11eb-95d4-3413e859799c",
  "date": "2021-08-11 22:45:05.391433+08:00",
  "type": "LiveEndedEvent",
  "data": {
    "user_info": {
      "name": "HiiroVTuber",
      "gender": "保密",
      "face": "http://i1.hdslb.com/bfs/face/b18661b383e8b9bf26a27c0fffc2cc135b9bb45c.jpg",
      "uid": 508963009,
      "level": 6,
      "sign": "901 IQ, 不是 425KG 的 debu, cat！在学中文【直播是晚上8点，在动态通知】"
    },
    "room_info": {
      "uid": 508963009,
      "room_id": 21919321,
      "short_room_id": 0,
      "area_id": 371,
      "area_name": "虚拟主播",
      "parent_area_id": 9,
      "parent_area_name": "虚拟主播",
      "live_status": 2,
      "live_start_time": 0,
      "online": 1621613,
      "title": "猫看舌尖上的中国",
      "cover": "https://i0.hdslb.com/bfs/live/new_room_cover/b6b551cfa6db7bc3d392a50adef02144eeacbc70.jpg",
      "tags": "英语,VUP,VTUBER,HIIRO,VTB",
      "description": "<div id=\"Layer1\" style=\"position: absolute; width: 100%; background-color: snow; z-index: -1;\"><img src=\"https://i0.hdslb.com/bfs/album/246e28898975b312ad54e3a88b26d07e1d392da5.png\" width=\"100%\"></div>\n<div style=\"padding-right: 10%;\">\n<div style=\"padding-top: 10px;\">\n<p style=\"text-align: right;\"><a style=\"color: #ef7097; text-decoration: none;\" href=\"https://jq.qq.com/?_wv=1027&amp;k=FtS84Vxf\" target=\"_blank\"><span style=\"text-shadow: -1px 0 white, 0 1px white,1px 0 white,0 -1px white; font-size: 1.5em; font-weight: bold;\">加入舰长群请点击此处加入门卫处：1168079129</span></a></p>\n</div>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-size: 1.2em; font-weight: bold;\">欢迎来到Hiiro的直播间！弹幕互动请遵守以下规则：</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">政治、宗教、冲塔、人身攻击等言论 ×</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">在直播时进行无关话题的讨论 ×</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">不跟节奏不出警，不当弹幕请留给管理员处理 ✓</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">包容、和谐地与大家一起享受直播 ✓</span></p>\n</div>\n<div style=\"padding-left: 50%; padding-right: 8%;\"><hr style=\"height: 1px; background-color: #ff80a7; border-top: 1px solid white; border-bottom: 1px solid white;\"></div>\n<div style=\"padding-right: 10%;\">\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-size: 1.2em; font-weight: bold;\">直播日程表：</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周一、周四：休息</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周二：轻松的内容（画画、写字、杂谈等）</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周三、周五：游戏直播（单人或联动）</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周六：杂谈、棉花糖、唱歌</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周日：学中文、做试卷</span></p>\n</div>"
    }
  }
}
```

- 直播间信息改变

```json
{
  "id": "b6165565-fa9b-11eb-a5cb-3413e859799c",
  "date": "2021-08-11 20:00:24.673434+08:00",
  "type": "RoomChangeEvent",
  "data": {
    "room_info": {
      "uid": 508963009,
      "room_id": 21919321,
      "short_room_id": 0,
      "area_id": 371,
      "area_name": "虚拟主播",
      "parent_area_id": 9,
      "parent_area_name": "虚拟主播",
      "live_status": 2,
      "live_start_time": 0,
      "online": 391467,
      "title": "猫看舌尖上的中国",
      "cover": "https://i0.hdslb.com/bfs/live/new_room_cover/b6b551cfa6db7bc3d392a50adef02144eeacbc70.jpg",
      "tags": "英语,VUP,VTUBER,HIIRO,VTB",
      "description": "<div id=\"Layer1\" style=\"position: absolute; width: 100%; background-color: snow; z-index: -1;\"><img src=\"https://i0.hdslb.com/bfs/album/246e28898975b312ad54e3a88b26d07e1d392da5.png\" width=\"100%\"></div>\n<div style=\"padding-right: 10%;\">\n<div style=\"padding-top: 10px;\">\n<p style=\"text-align: right;\"><a style=\"color: #ef7097; text-decoration: none;\" href=\"https://jq.qq.com/?_wv=1027&amp;k=FtS84Vxf\" target=\"_blank\"><span style=\"text-shadow: -1px 0 white, 0 1px white,1px 0 white,0 -1px white; font-size: 1.5em; font-weight: bold;\">加入舰长群请点击此处加入门卫处：1168079129</span></a></p>\n</div>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-size: 1.2em; font-weight: bold;\">欢迎来到Hiiro的直播间！弹幕互动请遵守以下规则：</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">政治、宗教、冲塔、人身攻击等言论 ×</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">在直播时进行无关话题的讨论 ×</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">不跟节奏不出警，不当弹幕请留给管理员处理 ✓</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">包容、和谐地与大家一起享受直播 ✓</span></p>\n</div>\n<div style=\"padding-left: 50%; padding-right: 8%;\"><hr style=\"height: 1px; background-color: #ff80a7; border-top: 1px solid white; border-bottom: 1px solid white;\"></div>\n<div style=\"padding-right: 10%;\">\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-size: 1.2em; font-weight: bold;\">直播日程表：</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周一、周四：休息</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周二：轻松的内容（画画、写字、杂谈等）</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周三、周五：游戏直播（单人或联动）</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周六：杂谈、棉花糖、唱歌</span></p>\n<p style=\"text-align: right;\"><span style=\"color: #ef7097; text-shadow: -1px 0 white,                0 1px white,1px 0 white,0 -1px white; font-weight: bold;\">周日：学中文、做试卷</span></p>\n</div>"
    }
  }
}
```

- 录播文件完成

```json
{
  "id": "9546dd4b-fab3-11eb-80cf-3413e859799c",
  "date": "2021-08-11 22:51:17.547143+08:00",
  "type": "FileCompletedEvent",
  "data": {
    "room_id": 21919321,
    "path": "/mnt/w/blive_records/21919321 - HiiroVTuber/blive_21919321_2021-08-11-200053.flv"
  }
}
```

- 硬盘空间不足
    
```json
{
  "id": "c9cf5192-f6d0-11eb-90ba-1c1b0d40d9ad",
  "date": "2021-08-07 00:10:16.437018+08:00",
  "type": "SpaceNoEnoughEvent",
  "data": {
    "path": "/mnt/w/blive_records",
    "threshold": 1073741824,
    "usage": {
      "total": 465748086784,
      "used": 465072795648,
      "free": 675291136
    }
  }
}
```

- 程序出现异常

```json
{
  "id": "ccca189c-f7e2-11eb-8994-1c1b0d40d9ad",
  "date": "2021-08-08 08:51:43.539891+08:00",
  "type": "Error",
  "data": {
    "name": "AssertionError",
    "detail": "Unhandled exception in event loop ..."
}
```

## Webhook 测试

https://webhook.site/

