# Business scenario lab

![Business Scenario Lab](showcase/cover.svg)

[简体中文](README.md) · [Architecture & roadmap · 中文](DEVELOPMENT.md) · [Checks](https://github.com/wenjun-uni/business-scenario-lab/actions/workflows/checks.yml) · **[Try it online](https://wenjun-uni-projects.wenjunzeng.chatgpt.site/demo/business-scenario-lab/)** · [Releases](https://github.com/wenjun-uni/business-scenario-lab/releases)

Compare four fictional business cases with a shared calculation. Adjust costs, margins, headcount, staffing costs, the earnings multiple and the ownership share. The exercise shows how each assumption changes the result.

![Business Scenario Lab · Sample session](showcase/preview.png)

## Explore the model

Open `index.html` in a modern browser. Everything works offline without additional packages.

1. Choose the neutral scenario **中性**. At CNY 160 million in cost of sales and a 20% gross margin, revenue is CNY 200 million.
2. A 4% net margin gives CNY 8 million in net profit. A multiple of six yields CNY 48 million for the whole business, or CNY 24 million for a 50% share in this example.
3. Switch to **亏损测试**. The page should suppress the earnings-based estimate.

## Limits

Staffing costs provide a separate check on the revenue assumptions. The example excludes assets, liabilities, cash flow and dividends. All inputs are invented for teaching. No company records or personal ownership data are bundled. Avoid entering confidential figures during demonstrations.

## Related projects

[Team Tool Costs](https://github.com/wenjun-uni/team-tool-costs) · [Order Checkup](https://github.com/wenjun-uni/order-checkup) · [All projects](https://github.com/wenjun-uni/wenjun-uni)

## License

[MIT](LICENSE) applies to the original code contributed here. Upstream code, third-party data, assets and trademarks retain their own terms.
