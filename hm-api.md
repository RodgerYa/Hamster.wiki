
### 用户

#### 新增用户

##### URL

```javascript
/api/user/create
```
##### 参数

|参数名|类型|必填|默认值|说明|
|---|:---:|:---:|:---:|---|
|loginName|String|true|-|登录名|
|name|String|true|-|用户名|
|password|String|true|-|密码|
##### 方法

- POST

##### 返回

```javascript
{
  success: true
    data: {
        userId: <String userId>
  },
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```

#### 用户登录

##### URL

```javascript
/api/user/login
```
##### 参数

|参数名|类型|必填|默认值|说明|
|---|:---:|:---:|:---:|---|
|loginName|String|true|-|登录名|
|password|String|true|-|密码|
##### 方法

- POST

##### 返回

```javascript
{
  success: true,
  data: {
        token: <String token>,
        userId: <String userId>
  },
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```

#### 注销登录

##### URL

```javascript
/api/user/loginOut
```

##### 方法

- POST

##### 返回

```javascript
{
  success: true,
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```
---

### 账户

#### 获取账户列表

##### URL

```javascript
/api/account/list
```

##### 方法

- GET

##### 返回

```javascript
{
  success: true,
  data: {
    totalAsserts: <Integer 总资产>,
    totalLiability: <Integer 总负债>,
    assertsAccounts: [
        id: <Number ID>,
        name: <String 账户名>,
        type: <Integer 账户类型>,
        balance: <Integer 账户余额（单位分）>
    ],
    liabilityAccounts: [
        id: <Number ID>,
        name: <String 账户名>,
        type: <Integer 账户类型>,
        amount: <Integer 当月已使用金额（单位分）>
    ]
  },
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```

#### 更新负债账户

##### URL

```javascript
/api/account/liability/{id}
```

##### 方法

- PATCH

##### 参数

|参数名|类型|必填|默认值|说明|
|:---:|:---:|:---:|:---:|---|
|oldName|String|true|-|原账户名|
|type|Integer|true|-|账户类型|
|newName|String|false|-|新账户名称|
|lineOfCredit|Integer|false|-|信用额度(分)|
|statementDate|Integer|false|-|出账日期|
|repaymentDate|Integer|false|-|还款日期|

##### 返回

```javascript
{
  success: true,
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```

#### 新增负债账户

##### URL

```javascript
/api/account/liability/create
```

##### 方法

- POST

##### 参数

|参数名|类型|必填|默认值|说明|
|:---:|:---:|:---:|:---:|---|
|type|LiabilityAccountTypeEnum|true|-|账户类型|
|name|String|true|-|账户名称|
|lineOfCredit|Integer|true|-|信用额度(分）|
|amount|Integer|true|-|已负债金额|
|statementDate|Integer|true|-|出账日|
|repaymentDate|Integer|true|-|还款日|
|description|Integer|false|-|账户描述|

##### 返回

```javascript
{
  success: true,
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```

####获取负债账户信息

一次获取账单项20条，滚动条下拉刷新获取更多。

##### URL

```javascript
/api/account/liability/{id}
```

##### 方法

- GET

##### 返回

```javascript
{
  success: true,
  data: {
    account: {
        id: <Integer ID>,
        name: <String 名称>,
        lineOfCredit: <Integer 信用额度（分）>,
        amount: <Integer 当月已使用金额（分）>,
        totalCost: <Integer 账户累计流出金额（分）>,
        statementDate: <Integer 出账日>,
        repaymentDate: <Integer 还款日>,
        created:<Date 创建时间>,
        creator:<String 创建用户>
    },
    billItem: [{
        // 账单项
    }]
  },
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```


#### 更新资产账户

##### URL

```javascript
/api/account/{id}
```

##### 方法

- PATCH

##### 参数

|参数名|类型|必填|默认值|说明|
|:---:|:---:|:---:|:---:|---|
|oldName|String|true|-|原账户名|
|newName|String|false|-|新账户名称|
|balance|Integer|false|-|余额|
|description| String | false |- | 描述|
##### 返回

```javascript
{
  success: true,
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```

#### 新增资产账户

##### URL

```javascript
/api/account/create
```

##### 方法

- POST

##### 参数

|参数名|类型|必填|默认值|说明|
|:---:|:---:|:---:|:---:|---|
|type|AccountTypeEnum|true|-|账户类型|
|name|String|true|-|账户名称|
|balance|Integer|true|-|余额(分）|
|description|Integer|false|-|账户描述|

##### 返回

```javascript
{
  success: true,
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```

####获取资产账户信息

一次获取账单项20条，滚动条下拉刷新获取更多。

##### URL

```javascript
/api/account/{id}
```

##### 方法

- GET

##### 返回

```javascript
{
  success: true,
  data: {
    account: {
        id: <Integer ID>,
        name: <String 名称>,
        balance: <Integer 余额（分）>,
        amount: <Integer 当月已使用金额（分）>,
        totalCost: <Integer 账户累计流出金额（分）>,
        totalIncome: <Integer 账户累计流入金额（分）>,
        created:<Date 创建时间>,
        creator:<String 创建用户>
    },
    billItem: [{
        // 账单项
    }]
  },
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}

```
####删除账户

##### URL

```javascript
/api/account/{id}
```

##### 方法

- DELETE

##### 参数

|参数名|类型|必填|默认值|说明|
|:---:|:---:|:---:|:---:|---|
|isAssetsAccount|Boolean|true|-|是否是资产账户|

##### 返回

```javascript
{
  success: true,
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```