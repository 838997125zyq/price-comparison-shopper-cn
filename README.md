# 比价购物助手 (Price Comparison Shopper CN)

<p align="center">
  <img src="https://img.shields.io/badge/version-1.1.0-blue.svg" alt="version">
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="license">
  <img src="https://img.shields.io/badge/platform-OpenClaw-orange.svg" alt="platform">
</p>

中国版比价购物助手，支持淘宝、京东、拼多多、唯品会多平台比价，自动搜索并返回最优价格和购买链接。

## 🎯 功能特性

- 🔍 **自动多平台搜索** - 同时搜索淘宝、京东、拼多多
- 📊 **价格对比表格** - 清晰展示各平台价格
- 🔗 **购买链接** - 提供可直接点击的购买链接
- 💡 **智能推荐** - 标注"最优选择"和"正品保障"
- 🏷️ **优惠信息** - 显示百亿补贴、政府补贴等优惠
- ⚡ **快速响应** - 2分钟内返回比价结果

## 🛒 支持平台

| 平台 | 支持类型 | 特点 |
|------|----------|------|
| 淘宝 | 百亿补贴、天猫、淘宝店铺 | 价格最低，选择多 |
| 京东 | 自营、全球购、拍拍二手 | 售后好，正品保障 |
| 拼多多 | 百亿补贴 | 日用百货价格低 |
| 唯品会 | 品牌特卖 | 衣服鞋子折扣多 |

## 📦 安装

### 前置条件

- OpenClaw 已安装并配置
- 浏览器自动化功能可用

### 安装步骤

1. 克隆仓库到本地 skills 目录：
```bash
cd ~/.openclaw/workspace/skills
git clone https://github.com/YOUR_USERNAME/price-comparison-shopper-cn.git
```

2. 重启 OpenClaw 或重新加载技能

## 🚀 使用方法

直接发送商品名称，支持以下触发方式：

```
帮我查一下 AirPods Pro 2 的价格
比价 iPhone 16 Pro 256GB
AirPods Pro 2 多少钱
查价格 MacBook Air
```

## 📋 输出示例

```
🛒 比价结果：AirPods Pro 2（第二代）

| 平台 | 价格 | 店铺类型 | 特色 | 购买链接 |
|------|------|----------|------|----------|
| 京东全球购 | ¥1068 | 买手店 | 闪电接口 | [链接] |
| 淘宝百亿补贴 | ¥1169 | 百亿补贴 | 政府补贴4% | [链接] |
| 京东自营 | ¥1398.6 | 自营 | 官方正品 | [链接] |
| 京东拍拍二手 | ¥998 | 自营二手 | 准新品 | [链接] |

💰 最优选择：京东全球购 ¥1068
🏆 正品保障：京东自营 ¥1398.6

⚠️ 购买建议：
- 追求性价比选京东全球购
- 追求售后保障选京东自营
- 想省钱可选拍拍二手准新品

🏷️ 当前优惠：
- 政府补贴4%
- 百亿补贴平台优惠
```

## 🎨 平台优先级建议

| 商品类型 | 推荐平台 | 原因 |
|---------|---------|------|
| 数码家电 | 京东自营 | 售后好，物流快，正品保障 |
| 衣服鞋子 | 唯品会 | 品牌折扣多，顺丰包邮 |
| 日用百货 | 拼多多百亿补贴 | 价格最低 |
| 全品类 | 淘宝百亿补贴 | 选择多，优惠力度大 |

## ⚙️ 配置

### 自定义设置

编辑 `skill.json` 可修改：
- 触发关键词
- 默认搜索平台
- 价格排序方式

### 环境变量

```bash
# 设置默认比价平台（可选）
export PRICE_COMPARE_DEFAULT_PLATFORMS="taobao,jd,pdd"

# 设置价格提醒阈值（可选）
export PRICE_COMPARE_ALERT_THRESHOLD="0.8"
```

## 📝 注意事项

1. **淘宝低价商品**（低于市场价30%以上）可能是：
   - 单只耳机补配（非整套）
   - 二手/翻新机
   - 华强北仿品
   - 购买前务必确认是"全新整套"

2. **京东全球购**价格虽低，但属于买手店，售后可能不如自营

3. **数码产品**建议优先选择：
   - 京东自营（售后最好）
   - 淘宝百亿补贴（价格最优+平台保障）

4. 价格实时变动，以实际页面为准

## 🔧 故障排除

### 无法获取价格
- 检查网络连接
- 确认浏览器自动化功能正常
- 尝试重新登录电商平台

### 价格不准确
- 价格实时变动，以实际页面为准
- 部分商品可能有多个SKU，价格不同

### 链接无法打开
- 链接可能已过期，请重新比价
- 部分商品可能已下架

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 提交 Issue
- 描述问题
- 提供复现步骤
- 附上错误日志

### 提交 PR
1. Fork 仓库
2. 创建分支 (`git checkout -b feature/xxx`)
3. 提交更改 (`git commit -am 'Add xxx'`)
4. 推送分支 (`git push origin feature/xxx`)
5. 创建 Pull Request

## 📄 许可证

[MIT](LICENSE)

## 🙏 致谢

- [OpenClaw](https://github.com/openclaw/openclaw) - AI 助手平台
- [什么值得买](https://www.smzdm.com) - 价格参考数据源

---

<p align="center">
  Made with ❤️ by ZYQ
</p>
