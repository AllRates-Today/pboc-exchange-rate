# 人民币汇率中间价 API：pboc-exchange-rate

[English](./README.md) | 简体中文

适用于 Node.js 和 TypeScript 的**人民币汇率中间价**客户端：中国人民银行授权中国外汇交易中心（CFETS）公布的官方汇率，涵盖美元、欧元、日元、港元、英镑等 25 种货币，每个交易日更新。零依赖，自带类型定义。

## 获取 API 密钥

在 [allratestoday.com/zh/register/](https://allratestoday.com/zh/register/) 注册即可获取免费 API 密钥，无需信用卡。最新汇率适用于所有套餐，历史数据需要付费套餐。

## 安装

```bash
npm install pboc-exchange-rate
```

需要 Node.js 18 或以上版本；也可在 Bun、Deno 和边缘运行时中使用。

## 用法

```js
import { getRate, getLatestRates, getRatesForDate, getHistory } from 'pboc-exchange-rate';

const apiKey = 'art_live_...';

// 最新美元兑人民币汇率
const pair = await getRate('USD', 'CNY', { apiKey });
console.log(pair.rate, pair.rate_date);

// 完整的最新汇率表
const table = await getLatestRates({ apiKey });

// 指定日期的汇率（付费套餐）
const day = await getRatesForDate('2026-06-30', { apiKey, source: 'USD', target: 'CNY' });

// 时间序列（付费套餐）
const series = await getHistory(
  { source: 'USD', target: 'CNY', from: '2026-01-01', to: '2026-11-01' },
  { apiKey }
);
```

不使用 SDK 时可直接调用 REST API：

```bash
curl "https://allratestoday.com/api/v1/central-bank/pboc/latest?source=USD&target=CNY" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## 返回字段

| 字段 | 含义 |
|---|---|
| `rate` | 每 1 单位 `source` 兑 `target` |
| `rate_date` | 汇率表日期 |
| `rate_type` | 汇率类型（此处为 `reference`） |
| `derived` | `true` 表示由汇率表推算（倒数或交叉汇率） |

## 数据说明

人民币汇率中间价于每个交易日上午 9:15 公布，常用于开票、记账、审计和合同结算。周末和节假日返回最近一个交易日的汇率，`rate_date` 会注明日期。历史数据可追溯至 2006 年。

进出口报关请使用[中国海关计征汇率](https://allratestoday.com/zh/tax-authority-rates-api/gacc/)（[gacc-exchange-rate](https://github.com/AllRates-Today/gacc-exchange-rate/blob/main/README-zh-CN.md)），不要直接使用当日中间价。

当前汇率表见[人民币汇率中间价页面](https://allratestoday.com/zh/central-bank-rates-api/pboc/)。AllRatesToday 与该机构没有隶属关系。

## 相关链接

- [AllRatesToday 中文官网](https://allratestoday.com/zh/)
- [汇率 API](https://allratestoday.com/zh/exchange-rate-api/) · [API 文档](https://allratestoday.com/zh/docs/) · [套餐与价格](https://allratestoday.com/zh/pricing/)
- [央行官方汇率 API](https://allratestoday.com/zh/central-bank-rates-api/) · [中国人民银行人民币汇率中间价](https://allratestoday.com/zh/central-bank-rates-api/pboc/) · [国家外汇管理局折算率](https://allratestoday.com/zh/central-bank-rates-api/safe/)
- [税务与海关汇率 API](https://allratestoday.com/zh/tax-authority-rates-api/) · [中国海关计征汇率](https://allratestoday.com/zh/tax-authority-rates-api/gacc/)
- [中国内地银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/cn/) · [香港银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/hk/)

## 许可证

MIT，见 [LICENSE](./LICENSE)。
