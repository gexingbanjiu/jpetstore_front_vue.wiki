###  **商品模块** 

#### 1.获取所有Category分类信息
**/catalog/categories**

>method:GET

> request

```
无
```
> response

fail
```
{
    "status": 1,
    "msg": "服务器异常"
}
```

success
```
{
    "status": 0,
    "data": [
        {
            "categoryId": "BIRDS",
            "name": "Birds",
            "description": "<image src=\"../images/birds_icon.gif\"><font size=\"5\" color=\"blue\"> Birds</font>"
        },
        {
            "categoryId": "CATS",
            "name": "Cats",
            "description": "<image src=\"../images/cats_icon.gif\"><font size=\"5\" color=\"blue\"> Cats</font>"
        }，
        ...
    ]
}
```
-------
#### 2.获取单个Category分类信息
**/catalog/categories/{id}**

> method:GET

> request

```
如：/catalog/categories/BIRDS
```
> response

fail
```
{
    "status": 1,
    "msg": "服务器异常"
}
```

success
```
{
    "status": 0,
    "data": {
        "categoryId": "BIRDS",
        "name": "Birds",
        "description": "<image src=\"../images/birds_icon.gif\"><font size=\"5\" color=\"blue\"> Birds</font>"
    }
}
```
-------
#### 3.获取某个Category分类下的所有Product信息
**/catalog/categories/{id}/products**

>method:GET

> request

```
如：/catalog/categories/BIRDS/products
```
> response

fail
```
{
    "status": 1,
    "msg": "服务器异常"
}
```

success
```
{
    "status": 0,
    "data": [
        {
            "productId": "AV-CB-01",
            "categoryId": "BIRDS",
            "name": "Amazon Parrot",
            "description": "<image src=\"../images/bird2.gif\">Great companion for up to 75 years"
        },
        {
            "productId": "AV-SB-02",
            "categoryId": "BIRDS",
            "name": "Finch",
            "description": "<image src=\"../images/bird1.gif\">Great stress reliever"
        }
    ]
}
```
-------
#### 4.获取单个Product小分类的信息
**/catalog/products/{id}**

>method:GET

> request

```
如：/catalog/products/K9-BD-01
```
> response

fail
```
{
    "status": 1,
    "msg": "服务器异常"
}
```

success
```
{
    "status": 0,
    "data": {
        "productId": "K9-BD-01",
        "categoryId": "DOGS",
        "name": "Bulldog",
        "description": "<image src=\"../images/dog2.gif\">Friendly dog from England"
    }
}
```
-------
#### 5.获取某个Product分类下的所有Item信息
**/catalog/products/{id}/items**

> request

```
如：/catalog/products/K9-BD-01/items
```
> response

fail
```
{
    "status": 1,
    "msg": "服务器异常"
}
```

success
```
{
    "status": 0,
    "data": [
        {
            "itemId": "EST-6",
            "productId": "K9-BD-01",
            "listPrice": 18.50,
            "unitCost": 12.00,
            "supplierId": 1,
            "status": "P",
            "attribute1": "Male Adult",
            "attribute2": null,
            "attribute3": null,
            "attribute4": null,
            "attribute5": null,
            "categoryId": "DOGS",
            "productName": "Bulldog",
            "productDescription": "<image src=\"../images/dog2.gif\">Friendly dog from England",
            "quantiy": 10000
        },
        {
            "itemId": "EST-7",
            "productId": "K9-BD-01",
            "listPrice": 18.50,
            "unitCost": 12.00,
            "supplierId": 1,
            "status": "P",
            "attribute1": "Female Puppy",
            "attribute2": null,
            "attribute3": null,
            "attribute4": null,
            "attribute5": null,
            "categoryId": "DOGS",
            "productName": "Bulldog",
            "productDescription": "<image src=\"../images/dog2.gif\">Friendly dog from England",
            "quantiy": 10000
        }
    ]
}
```
-------
#### 6.获取单个Item商品的信息
**/catalog/items/{id}**

>method:GET

> request

```
如：/catalog/items/EST-10
```
> response

fail
```
{
    "status": 1,
    "msg": "服务器异常"
}
```

success
```
{
    "status": 0,
    "data": {
        "itemId": "EST-10",
        "productId": "K9-DL-01",
        "listPrice": 18.50,
        "unitCost": 12.00,
        "supplierId": 1,
        "status": "P",
        "attribute1": "Spotted Adult Female",
        "attribute2": null,
        "attribute3": null,
        "attribute4": null,
        "attribute5": null,
        "categoryId": "DOGS",
        "productName": "Dalmation",
        "productDescription": "<image src=\"../images/dog5.gif\">Great dog for a Fire Station",
        "quantiy": 10000
    }
}
```
-------
#### 7.获取某个category下的所有item信息
 **/catelog/{id}/items** 

> method:GET

>request

```
如:catalog/BIRDS/items
```
> response

```
"status": 0,
    "data":[
         {
            "itemId": "EST-10",
            "productId": "K9-DL-01",
            "listPrice": 18.50,
            "unitCost": 12.00,
            "supplierId": 1,
            "status": "P",
            "attribute1": "Spotted Adult Female",
            "attribute2": null,
            "attribute3": null,
            "attribute4": null,
            "attribute5": null,
            "categoryId": "DOGS",
            "productName": "Dalmation",
            "productDescription": "<image src=\"../images/dog5.gif\">Great dog for a Fire Station",
            "quantiy": 10000
        },
        {
            "itemId": "EST-1",
            "productId": "FI-SW-01",
            "listPrice": 16.50,
            "unitCost": 10.00,
            "supplierId": 1,
            "status": "P",
            "attribute1": "Large",
            "attribute2": null,
            "attribute3": null,
            "attribute4": null,
            "attribute5": null,
            "categoryId": "FISH",
            "productName": "Angelfish",
            "productDescription": "<image src=\"../images/dog5.gif\">Great dog for a Fire Station",
            "quantiy": 10000
        },
        ...
    ]
```


