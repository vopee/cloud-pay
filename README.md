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

主要接口列表

接口功能	         路径	                        说明
刷卡支付	        /cpay/cpay/micro_pay	        微信付款码 / 支付宝条码支付
小程序/公众号支付	/cpay/official_account_pay	获取 prepay_id 唤起支付
订单查询	        /cpay/cpay/query_order	        根据商户订单号查询详情
申请退款	        /cpay/cpay/refund	        支持部分退款，原路返回
退款查询	        /cpay/cpay/query_refund_order	根据退款单号查询退款状态
多条件订单列表	/cpay/cpay/query_order_list	分页查询支付单+退款单混合列表

#### 特技

1.  使用 Readme\_XXX.md 来支持不同的语言，例如 Readme\_en.md, Readme\_zh.md
2.  Gitee 官方博客 [blog.gitee.com](https://blog.gitee.com)
3.  你可以 [https://gitee.com/explore](https://gitee.com/explore) 这个地址来了解 Gitee 上的优秀开源项目
4.  [GVP](https://gitee.com/gvp) 全称是 Gitee 最有价值开源项目，是综合评定出的优秀开源项目
5.  Gitee 官方提供的使用手册 [https://gitee.com/help](https://gitee.com/help)
6.  Gitee 封面人物是一档用来展示 Gitee 会员风采的栏目 [https://gitee.com/gitee-stars/](https://gitee.com/gitee-stars/)
