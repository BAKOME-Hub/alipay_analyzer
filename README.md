# 💰 BAKOME Alipay Analyzer – 支付宝账单分析器

**用 Rust 编写，一键解析支付宝 CSV，生成 HTML 报表 + 图表。本地运行，隐私安全。**

[![MIT 许可证](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Rust-1.80%2B-orange)](https://www.rust-lang.org/)

## ✨ 核心功能

- 📂 解析支付宝导出的 CSV 账单
- 🏷️ 自动分类（餐饮、交通、购物、红包等）
- 📊 收入/支出/净储蓄/日均支出统计
- 🥧 消费分类饼图 + 月度收支趋势折线图
- 🏆 消费最多商家 Top 10
- 📄 生成离线可用的 HTML 报告（Chart.js）
- 🔌 可选 JSON 输出
- 🛡️ 所有数据本地处理，不上传

## 🚀 快速开始

```bash
git clone https://github.com/BAKOME-Hub/alipay_analyzer.git
cd alipay_analyzer
cargo build --release
./target/release/alipay_analyzer -i 支付宝账单.csv -o 报告.html
