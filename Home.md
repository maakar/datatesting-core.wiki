# Welcome to the datatesting-core Wiki

**datatesting-core** is a high-performance Java 21 library for data comparison, testing, and pipeline reconciliation built on [DataFrame-EC](https://github.com/vmzakharov/dataframe-ec) and [Eclipse Collections](https://github.com/eclipse/eclipse-collections).

---

## Documentation Overview

| Guide | Description |
|---|---|
| 🚀 **[Getting Started](Getting-Started)** | Installation, prerequisites, and building your first pipeline |
| 📖 **[API Reference](API-Reference)** | Detailed reference for pipelines, data sources, filters, comparators, and stores |
| 💡 **[Full Example](Examples)** | Complete end-to-end example comparing datasets and writing reports |
| 🗄️ **[Database Connectors](Database-Connectors)** | Azure SQL, GCP Cloud SQL, and AWS RDS configuration with 6 auth methods |
| 🧩 **[Extending the Framework](Extending-the-Framework)** | Implementing custom filters, field comparators, enrichment services, and listeners |
| 📦 **[Dependencies](Dependencies)** | Runtime and compile-time dependency footprint |

---

## Contributor Guides

| Guide | Description |
|---|---|
| 🛠️ **[Development Approach](Development-Approach)** | Architecture principles, zero-corporate-residue policy, and design standards |
| 🧪 **[Testing Guide](Testing-Guide)** | How to run the test suite, test categories, and coverage expectations |
| 🌿 **[Branching Strategy](Branching-Strategy)** | Branching model (`main`, `staging`, `feature/*`), commit standards, and PR requirements |

---

## Recommended Learning Path

1. Start with **[Getting Started](Getting-Started)** to set up the library dependency.
2. Review the **[API Reference](API-Reference)** for key abstractions (`AnalysisPipeline`, `SortMergeCompare`, `DataFrameFilterChain`).
3. Follow the **[Full Example](Examples)** for an end-to-end walkthrough.
4. If testing data in live databases, read **[Database Connectors](Database-Connectors)**.
5. If adding domain logic or custom comparison rules, see **[Extending the Framework](Extending-the-Framework)**.
