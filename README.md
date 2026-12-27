# 刘灿 · 年报洞察作品集（个人主页）

> 在线访问：<https://lcan050619.github.io/>

这是刘灿（合肥大学 · 智能科学与技术 · 2027 届）的个人作品集主页，用于集中展示两个以公开年报为数据母体的数据分析看板作品，面向采购 / 仓储储运 / 供应链 / 电商运营 / 项目助理岗位求职。

## 展示的作品

| 项目 | 在线看板 | 源码仓库 | 核心内容 |
| --- | --- | --- | --- |
| 医药采购储运流程与经营分析看板（国药一致 000028 · 2025 年报） | <https://lcan050619.github.io/pharma-procurement-logistics-dashboard/> | <https://github.com/LCan050619/pharma-procurement-logistics-dashboard> | 8 个视图 · 32 条业务 SQL + 1 条溯源 · 32/32 勾稽 · 19 张数据表 · OpenBoxes / OpenLMIS 流程知识库 |
| 电商运营年报数据分析看板（三只松鼠 300783 · 2025 年报） | <https://lcan050619.github.io/ecommerce-annual-report-dashboard/> | <https://github.com/LCan050619/ecommerce-annual-report-dashboard> | 7 个视图 · 28 条业务 SQL + 1 条溯源 · 16/16 勾稽 · 14 张数据表 · 品类归因 / 平台集中度 / 经销商健康度 |

两个看板均满足：零第三方运行时依赖（Python 3 标准库 + SQLite + 原生 JS + 本地 Apache ECharts）、页面数字全部由 SQL 实时计算、逐项与年报原文勾稽、支持浅色 / 深色双主题与打印导出、通过 GitHub Pages 公网发布。

## 本仓库结构

```
lcan050619.github.io/
├── index.html                 # 单文件个人作品集（内联 CSS/JS，支持深浅色切换）
├── assets/
│   ├── pharma-brief.png       # 医药看板高管摘要首屏截图
│   └── ecom-brief.png         # 电商看板高管摘要首屏截图
└── README.md
```

## 数据声明

主页所展示的两个看板均以相关上市公司公开披露的 2025 年年度报告为数据母体，仅作学习型作品展示；所有指标为公开数据或由其直接推导的比率，不包含任何内部数据，不代表相关公司观点，不构成任何投资建议。
