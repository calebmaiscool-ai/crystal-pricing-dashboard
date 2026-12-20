# 🔮 Crystal Pricing Dashboard · 水晶跨境选品定价看板

A small, single-file web tool I built for my own crystal side business:
sourcing crystal clusters in Donghai / Lianyungang, China, and selling them
from Melbourne, Australia.

为我自己的水晶副业做的小工具：在连云港/东海选货，回墨尔本销售。
填进价和重量，自动算邮费档、Etsy 费用和单件利润，判断这件货能不能买。

## Why I built it · 为什么做这个

Crystal clusters are fragile and Australia Post pricing jumps at 500g packed
(A$11.70 → A$16.00), so a piece that looks profitable in the market can lose
money once postage and Etsy fees are counted. I wanted a calculator that
answers one question while I'm standing in the market with a small scale:
**"Can I buy this piece, and at what price should I sell it?"**

水晶簇易碎，澳洲邮费在打包 500g 处跳档。站在东海市场里拿着小秤时，
我需要一个工具直接回答：**这件能不能买、卖多少钱才赚钱？**

## Features · 功能

- **Profit calculator** — purchase price (¥ → A$), item + packaging weight,
  freight allocation, packaging cost, selling price and postage charged
- **Australia Post postage bands** — ≤500g packed A$11.70, >500g A$16.00,
  with a warning when a piece crosses the band
- **Etsy fee model** — 6.5% transaction fee, 3% + A$0.25 payment processing
  (AU buyers), ~A$0.31 listing fee, optional 10% GST on fees
- **Buy / caution / don't-buy verdict** plus the suggested price for a
  A$10 profit target
- **English listing generator** — origin, size and styling copy only,
  no healing or medical claims
- **Selection list** — save pieces while sourcing, stored in `localStorage`,
  exportable to CSV

## Usage · 使用

Open `index.html` in any browser. No build step, no dependencies,
all calculations run locally.

直接用浏览器打开 `index.html` 即可，无需安装，计算全在本地完成。

## Fee basis · 费用依据

Checked December 2026; verify current rates before relying on them:

- Australia Post domestic: A$11.70 up to 500g packed, A$16.00 above
- Etsy: 6.5% transaction fee on price + postage, 3% + A$0.25 payment
  processing for Australian buyers, ~A$0.31 listing fee, +10% GST on fees
  when no ABN/GST details are supplied

## About me · 关于我

Mingyang Ma (Caleb), Bachelor of Finance and Business Analytics at the
University of Melbourne (2028), previously interned in crystal crafts export
(English catalogue, overseas inquiries, quotations and export orders) and
built an English e-commerce site for the Australian market. This project
connects that experience with my goal of studying e-commerce and internet
computing at postgraduate level.

墨尔本大学金融与商业分析本科在读（2028届），做过水晶工艺品出口实习
（英文目录、海外询盘、报价、出口订单），也在澳洲搭过英文电商站。
这个项目把那些经验和我之后想读的电子商务方向连了起来。

## License

MIT
