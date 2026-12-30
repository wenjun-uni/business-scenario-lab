# 经营情景模拟器

![Business Scenario Lab](showcase/cover.svg)

[English](README.en.md) · [架构、开发与路线图](DEVELOPMENT.md) · [自动测试](https://github.com/wenjun-uni/business-scenario-lab/actions/workflows/checks.yml) · **[在线演示](https://wenjun-uni-projects.wenjunzeng.chatgpt.site/demo/business-scenario-lab/)** · [发布版本](https://github.com/wenjun-uni/business-scenario-lab/releases)

用同一组公式比较亏损、保守、中性和乐观四种情景。页面展示营收、税后净利润、权益估算及假设变化的敏感性。所有金额均为虚构教学数据。

![Business Scenario Lab · 示例画面](showcase/preview.png)

## 运行

下载仓库后用现代浏览器打开 `index.html`。无需服务器、网络或第三方包。点击预设情景，拖动滑块调整成本、毛利率、净利率、人数、人工成本、市盈率及权益比例。

## 验算

中性情景的销售成本为 1.6 亿元，毛利率 20%，所以收入为 2 亿元。净利率 4% 对应净利润 800 万元。按 6 倍市盈率估算，全部权益为 4,800 万元，50% 的份额为 2,400 万元。

切到“亏损测试”时，模型停止计算市盈率估值。人工成本仅用于检查收入假设。页面未包含任何真实企业、个人持股资料或历史经营数据，也未对资产、负债、现金流或分红进行估值。

## 相关项目

[Team Tool Costs](https://github.com/wenjun-uni/team-tool-costs) · [Order Checkup](https://github.com/wenjun-uni/order-checkup) · [作品目录](https://github.com/wenjun-uni/wenjun-uni)

## 许可范围

本项目的原创代码采用 [MIT 许可](LICENSE)。上游代码、第三方数据、素材和商标分别遵循原有条款。
