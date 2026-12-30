# 虎皮椒支付集成规范

## 1. 支付服务

本项目使用虎皮椒（XunhuPay）作为第三方支付服务商，通过其官方支付 API 完成支付集成。

## 2. 我的凭证

| 参数 | 值 |
|---|---|
| APPID | 你的 APPID |
| SECRET | 你的 SECRET |

## 3. 对接资料

| 资料 | 索引 |
|---|---|
| Skill| `xunhupay-payment` |
| SDK | `/docs/domains/payment/SDK` |
| API 文档 | [发起支付接口](https://www.xunhupay.com/doc/api/pay.html) · [订单查询接口](https://www.xunhupay.com/doc/api/search.html) · [退款接口](https://www.xunhupay.com/doc/api/refund.html) |


## 2. SDK
使用项目提供的虎皮椒 PHP SDK（demo作为参考），优先复用 SDK 中的工具类和方法，不重复实现签名生成、HTTP 请求等功能。

## 2. 官方文档

开发前必须阅读官方文档，以官方文档为唯一接口依据。

| 文档 | 地址 |
|---|---|
| 文档首页 | https://www.xunhupay.com/doc/ |
| 准备工作 | https://www.xunhupay.com/doc/prepare.html |
| 发起支付 | https://www.xunhupay.com/doc/api/pay.html |
| 订单查询 | https://www.xunhupay.com/doc/api/search.html |
| 退款接口 | https://www.xunhupay.com/doc/api/refund.html |


## 3. 开发要求

### 3.1 代码组织

- 将虎皮椒支付相关代码独立封装。
- 避免支付接口逻辑与业务逻辑耦合。
- 遵循项目现有 Laravel 架构及代码规范。
- 优先复用项目已有的订单、支付记录及业务模型。

### 3.2 支付功能

根据业务需求实现以下功能：

- 发起支付：向虎皮椒提交支付请求。
- 异步通知：接收并处理虎皮椒的支付结果通知。
- 订单查询：主动查询第三方支付订单状态。
- 退款处理：根据业务需求及官方接口权限实现退款。

### 3.3 安全要求

- APPID、APPSECRET 等敏感配置必须通过环境变量管理。
- 严格按照官方文档实现签名生成与验证。
- 服务端必须验证异步通知的签名。
- 校验订单号、订单金额及支付状态。
- 不得仅凭前端跳转判断支付成功。
- 异步通知必须实现幂等处理，防止重复执行支付业务。
- 不得将密钥硬编码在源代码中。

## 4. AI 开发要求

开始开发前：

1. 阅读本规范及虎皮椒官方文档。
2. 检查项目现有订单、支付记录及业务模型。
3. 分析支付发起、异步通知和订单状态更新流程。
4. 制定符合项目现有架构的集成方案。
5. 不得猜测官方 API 参数、签名算法及返回格式。

完成开发后：

1. 检查接口参数及签名实现。
2. 检查异步通知验证和幂等处理。
3. 编写支付成功、支付失败及重复通知测试。
4. 运行项目要求的代码格式检查和测试。

## 5. 实现原则

- 官方文档优先。
- 服务端验证支付结果。
- 支付接口与业务逻辑职责分离。
- 敏感配置安全管理。
- 遵循项目现有架构和代码规范。

```php
// 1. 准备 API 请求参数
$datas = [
'appid' => '你的AppID',
'trade_order_id' => 'ORDER123',
'total_fee' => '10.00',
'title' => '商品名称',
'notify_url' => 'https://example.com/notify',
'return_url' => 'https://example.com/return',
];

// 2. 生成签名
$hashkey = '你的AppSecret';

$datas['hash'] = generate_xh_hash($datas, $hashkey);

// 3. 发送 API 请求
$url = '虎皮椒统一下单接口地址';

$response = XH_Payment_Api::http_post($url, $datas);
```

## API 工具类（API Helper Class）
