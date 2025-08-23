# 系统架构模块

## 接口融合层
- **SystemApi 融合**
    - Finger 系统接口
- **MerchantApi 融合**
    - 商户系统接口
- **AppApi 融合**
    - 终端 APP 接口
- **WebApi 融合**
    - 网站接口
- **TradeApi 融合**
    - 交易网站接口
- **Socket 网关**
    - WebSocket 网关
- **Developer Api**
    - 开发者系统接口

## 基础服务层
- **通信服务（Communication）**
  - 所有通信消息相关
- **Auth 服务**
  - 交互授权相关
- **UMS 服务**
  - 用户管理相关
- **配置中心（Configuration）**
  - 整个系统配置
- **通用功能(Common)**
  - 存放一些基础功能

## 业务功能层
- **功能订阅(Feature Subscription)**
  - 交易商付费功能相关
  - 用户付费功能相关
  - 开发者付费功能相关
- **市场行情(Market Data)**
  - 市场ticker数据
  - 行情数据
  - 新闻数据
- **交易系统(Trading)**
  - 订单交易
  - 订单管理
- **资金系统(Fund)**
  - 钱包管理
  - 资金流水
- **社交系统(Social)**
  - 交友、聊天、文章等
- **统计系统(Statistics)**
  - 排行榜
  - 平台数据统计
- **客服系统(Agent)**
  - 客服管理相关
- **营销系统(Marketing)**
  - 活动管理
  - 活动记录
- **审核体系(Audit)**
  - 审核记录
  - 审核策略
