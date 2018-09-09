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
        balance: <Integer 账户余额（单位分）>
    ],
    liabilityAccounts: [
        id: <Number ID>,
        name: <String 账户名>,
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
#### 删除账户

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

#### 新增账单项

> 新增账单项，同步修改相应账户余额，添加操作流水

##### URL

```javascript
/api/bill/create
```

##### 方法

- POST

##### 参数

|参数名|类型|必填|默认值|说明|
|:---:|:---:|:---:|:---:|---|
|costType|CostTypeEnum|true|-|消费类型|
|isIncome|Boolean|true|-|是否是收入|
|fromAssetsAccount|Boolean|true|-|是否是资产账户|
|amount|Integer|true|-|金额(分）|
|accountId|Integer|true|-|账户id|
|note|String|false|-|备注|

##### 返回

```javascript
{
  success: true,
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```

#### 获取账单列表
> 无筛选条件下，随账单信息一同返回，月账单统计数据【月结余、月收入、月支出】

##### URL

```javascript
/api/bill/list
```

##### 方法

- GET

##### 参数

|参数名|类型|必填|默认值|说明|
|:---:|:---:|:---:|:---:|---|
|assetsAccount|Boolean|false|-|是否是资产账户|
|period|AccountPeriodEnum|false|-|帐期|
|accountId|Boolean|false|-|账户ID|
|costType|Boolean|false|-|消费类型|


##### 返回

```javascript
{
  success: true,
  data: {
    dailyBill: [{
        time: <Date 创建时间>,
        dailyBalance: <Integer 日结余>,
        dailyIncome: <Integer 日收入>,
        dailyCost:  <Integer 日支出>,
        billitems: [{
            id: <Integer ID>,
            isIncome: <Boolean 是否是收入>,
            costType: <costTypeEnum 消费类型>,
            amount: <Integer 发生金额（分）>
        }],
    }],
    monthlyIncome: <Integer 月累计收入>,
    monthlyCost: <Integer 月累计支出>,
    monthlyBalance: <Integer 月结余>
  }
}
```

#### 获取账单项详情

##### URL

```javascript
/api/bill/{id}
```

##### 方法

- GET

##### 返回

```javascript
{
  success: true,
  data: {
    dailyBill: [{
        time: <Date 创建时间>,
        dailyBalance: <Integer 日结余>,
        dailyIncome: <Integer 日收入>,
        dailyCost:  <Integer 日支出>,
        billitem: [
            id: <Integer ID>,
            userId: <Integer 用户ID>,
            created: <Date 创建时间>,
            accountName: <String 账户名称>,
            isIncome: <Boolean 是否是收入>,
            costType: <costTypeEnum 消费类型>,
            amount: <Integer 发生金额（分）>,
            note: <Optional<String> 备注>
        ],
    }],
    monthlyIncome: <Integer 月累计收入>,
    monthlyCost: <Integer 月累计支出>,
    monthlyBalance: <Integer 月结余>
  }
}
```

#### 删除账单项

> 只删除记录，不撤销金额修改的操作

##### URL

```javascript
/api/bill/{id}
```

##### 方法

- DELETE

##### 返回

```javascript
{
  success: true,
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```


#### 更新账单项

> 同步修改相应账户余额，添加操作流水

##### URL

```javascript
/api/bill/update
```

##### 方法

- PATCH

##### 参数

|参数名|类型|必填|默认值|说明|
|:---:|:---:|:---:|:---:|---|
|id|Integer|true|-|ID|
|accountId|Integer|true|-|账户id|
|isIncome|Boolean|true|-|是否是收入|
|fromAssetsAccount|Boolean|true|-|是否是资产账户|
|costType|CostTypeEnum|false|-|消费类型|
|amount|Integer|false|-|金额(分）|
|note|String|false|-|备注|

##### 返回

```javascript
{
  success: true,
  errCode: < Number 错误码 >,
  errMessage: < String 错误信息 >
}
```


