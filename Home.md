**接口说明**
---
订单详情

**请求类型**
---
`POST` 
**请求地址**
---
/norder/detail

**参数列表**
---
| 参数名称 | 数据类型 | 是否必填 | 参数说明|
| ------- | ------- | -------| ------ |
| order_id |  int | Y | 订单Id |



**返回数据**
---
```
{
    "status": 1,
    "data": {
        "order_info": {
            "Orders": {
                "oid": "7",
                "sn": "2015121523212719",
                "seller_id": "",
                "seller_name": "",
                "buyer_id": "1",
                "buyer_name": "",
                "status": "",
                "payment": "online",
                "order_amount": "225.00",
                "goods_amount": "0.00",
                "pay_details": "",
                "discount": "0.00",
                "spend_time": "1450196487",
                "finished_time": "",
                "create_time": "1450192887",
                "consignee": "黄先生",
                "tel": "15986633874",
                "address": "深圳市南山区东西湖路",
                "lat": "112.1231132",
                "lon": "86.12311321",
                "libs_id": ""
            }
        },
        "order_goods": [
            {
                "OGoods": {
                    "rec_id": "1",
                    "order_id": "7",
                    "goods_id": "1",
                    "goods_name": "羊城(软白)",
                    "type": "1",
                    "price": "25.00",
                    "making_up_price": "125",
                    "quantity": "5",
                    "goods_image": "/cyh/2014/12/02/201412021053307.png",
                    "comment": "",
                    "credit_value": "",
                    "is_valid": ""
                }
            },
            {
                "OGoods": {
                    "rec_id": "2",
                    "order_id": "7",
                    "goods_id": "1",
                    "goods_name": "羊城(软白)",
                    "type": "2",
                    "price": "25.00",
                    "making_up_price": "25",
                    "quantity": "1",
                    "goods_image": "/cyh/2014/12/02/201412021053307.png",
                    "comment": "",
                    "credit_value": "",
                    "is_valid": ""
                }
            },
            {
                "OGoods": {
                    "rec_id": "3",
                    "order_id": "7",
                    "goods_id": "1",
                    "goods_name": "羊城(软白)",
                    "type": "1",
                    "price": "25.00",
                    "making_up_price": "75",
                    "quantity": "3",
                    "goods_image": "/cyh/2014/12/02/201412021053307.png",
                    "comment": "",
                    "credit_value": "",
                    "is_valid": ""
                }
            }
        ],
        "store_info": [] //抢单商家信息
    },
    "errcode": 0
}
```
