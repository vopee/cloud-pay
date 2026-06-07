# CloudPay

#### 介绍
云支付为您提供开放可靠的聚合收款技术服务和商户管理功能。云支付支持刷卡支付、扫码支付、小程序支付多种支付方式。服务商也可使用云支付提供的HTTPS 接口，将云支付集成进自己的系统中，为商户提供的个性化解决方案。

#### 背景
> 原腾讯云支付（CloudPay）即将下架，我们提供一套**基本兼容、可本地私有化部署**的平替解决方案。  
> 支持微信支付、支付宝聚合收款，涵盖刷卡支付、扫码支付、小程序支付、公众号支付等场景，并提供完整的订单、退款管理及多条件查询能力。


#### 介绍

**CloudPay** 是一个开放可靠的聚合收款技术服务网关，面向商户和服务商提供统一的支付接口。  
它基本兼容原腾讯云支付的 API 规范（HMAC‑SHA256 签名、JSON 请求/响应结构），支持：

- ✅ 刷卡支付（微信付款码 / 支付宝条码）
- ✅ 扫码支付（微信小程序 / 公众号 / 支付宝第三方应用）
- ✅ 订单查询 & 退款管理
- ✅ 支付结果异步回调
- ✅ 多条件订单列表查询（支付单 + 退款单混合返回）

服务商可将 CloudPay 轻松集成进自有系统，为商户提供个性化的支付解决方案。

#### 核心特性

| 特性 | 说明 |
|------|------|
| **API 兼容** | 基本兼容原腾讯云支付接口，平滑迁移，只需部分修改业务代码 |
| **多渠道支持** | 微信支付（`pay_platform=1`）、支付宝（`pay_platform=2`） |
| **多种交易类型** | 刷卡支付(`trade_type=1`)、小程序/公众号支付(`trade_type=3/9`) |
| **统一签名** | HMAC‑SHA256，仅对 `request_content` 签名，简洁安全 |
| **可本地私有化部署** | 支持 Docker、Jar、源码运行，数据自主可控 |
| **异步回调** | 支付/退款结果通过回调通知商户，支持重试机制 |
| **丰富查询** | 订单详情查询、退款单查询、多条件分页列表查询 |
| **完整状态枚举** | 订单状态、退款状态、支付平台等均提供详细枚举值 |

#### API概览

所有接口均使用 POST 方法，Content-Type 为 application/json，需要携带 authen_info 签名头。

![主要接口列表](https://jbt-demo.oss-cn-heyuan.aliyuncs.com/20260607/2a4c6ae4-177a-46c5-9ebc-387631990374.png)

#### 接口文档

1.  小程序API文档 [查看](https://gitee.com/freedomdouble/cloud-pay/blob/master/%E5%B0%8F%E7%A8%8B%E5%BA%8FAPI%E6%96%87%E6%A1%A3.html)
2.  微信公众号/支付宝第三方应用API文档 [查看](https://gitee.com/freedomdouble/cloud-pay/blob/master/%E5%BE%AE%E4%BF%A1%E5%85%AC%E4%BC%97%E5%8F%B7/%E6%94%AF%E4%BB%98%E5%AE%9D%E7%AC%AC%E4%B8%89%E6%96%B9%E5%BA%94%E7%94%A8API%E6%96%87%E6%A1%A3.html)
3.  刷卡支付接口对接文档 [查看](https://gitee.com/freedomdouble/cloud-pay/blob/master/%E5%88%B7%E5%8D%A1%E6%94%AF%E4%BB%98%E6%8E%A5%E5%8F%A3%E5%AF%B9%E6%8E%A5%E6%96%87%E6%A1%A3.html)
4.  多条件查询接口对接文档 [查看](https://gitee.com/freedomdouble/cloud-pay/blob/master/%E5%A4%9A%E6%9D%A1%E4%BB%B6%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3%E5%AF%B9%E6%8E%A5%E6%96%87%E6%A1%A3.html)

#### 对账平台

![原图](https://jbt-demo.oss-cn-heyuan.aliyuncs.com/20260607/3c537c6f-366e-4c4b-b176-8b86879c0417.png)
![原图](https://jbt-demo.oss-cn-heyuan.aliyuncs.com/20260607/988fd693-7ca9-4e5c-a43f-df650461fd02.png)
![原图](https://jbt-demo.oss-cn-heyuan.aliyuncs.com/20260607/c1465c01-ab0e-47ec-af55-79ad7e913c5a.png)

#### 其他功能

- 支持拓展私域会员小程序：支付即会员、支付即营销、支付即服务
- 支持拓展私域会员小程序：支付即会员、支付即营销、支付即服务
- 支持拓展私域会员小程序：支付即会员、支付即营销、支付即服务

#### 联系我们

<img src="https://jbt-demo.oss-cn-heyuan.aliyuncs.com/20260607/1e43c0d1-2669-4510-a07a-c9b3cfa0afe3.jpg" width="200" />