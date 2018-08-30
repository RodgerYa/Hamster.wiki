## 用户

用户服务为【用户、权限】两模块组成，通过赋予动作赋予用户权限。

- 登录： 用户登录输入登录名与密码，前端对密码进行加密后发送到后端验证，获取到返回的token后在本地存储，登录/注册外其他操作均需要在请求的header 中 携带服务生成的 token（每次重新登录会重新更新，过期时间为 1 小时，期间对服务的成功请求均重新刷新token有效期）
- 注册：按照`新增用户`接口定义提交表单，注册成功后会自动登录且跳转到记账明细页面。
  - 用户组创建
  预留功能，新增实体 `userGroup: groupId,groupName`

## 账户
资产账户与负债账户表现行为差异较大，为不同实体。
### 实体
1. 资产账户 `AssetAccount`: 
`id`, `accountName`, `balance`，`created`, `creator`, `modifier`, `modified`, `remark`

2. 负债账户 `LiabilityAccount`:
`id`, `accountName`, `lineOfCredit`，`statementDate`, `RepaymentDate`, `debt`, `created`, `creator`, `modifier`, `modified`, `remark`
【 账单日 `statementDate`,还款日 `RepaymentDate`, 信用额度 `lineOfCredit` 】

3. `billItem`: `id, userid, created, accountId, costTypeEnum, amount`
  用户通过【记账】动作添加【款项】，款项拥有【用户、创建时间、支付账户、支出类型、消费金额（分）】，后续根据款项的【创建时间】统计为【日账单、月账单、年账单】，根据【支出类型】统计为【消费占比】，【支付账户】统计为【支付习惯】。
帐期账单: `id, expenditure, income, List<BillItem>`

### 行为
  - 添加账户
  用户添加账户，一个用户可新增多个账户，家庭组内共享账户，新增账户后，同步更新用户/用户组资产
	输入：`accountName, isProperty, balance, created(服务器时间），created(当前登陆用户），modifier（当前操作用户），modified（服务器时间）`
	输出：Account
  - 修改账户
  用户修改，可修改余额，修改后同步更新用户/用户组资产，记录新余额、修改人、修改时间
  - 删除账户
  用户删除账户，保留记录一个月/直接删除账户，只保存删除记录
  - 还款动作
负债账户还款日前需进行还款，根据`balance`是否为负判断是否已经还款，进行还款动作后，根据还款金额，累加至balance。
【注意：类似与花呗这种，每月还款金额与使用金额可以不等，可能需要添加冗余字段】
  - 负债账户出账日/还款日提醒
负债账户到出账日/还款日后推送消息提醒。

### 统计
1.资产 `property`
账户余额累计为用户/用户组资产。账户修改/记账动作发生，同步更新用户/用户组资产

2.负债 `debt`
  借贷金额累计为用户/用户组负债

3.账单 `bill`
