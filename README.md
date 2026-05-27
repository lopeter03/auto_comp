# Automated Compliance Reporting & Dashboard

**This project** consolidates **finance sector data**, applies compliance rules, and generates **reports and dashboards with a single run**. It is designed as a business showcase of automation and decision support.

---

## 📊 Business Value (Pain Points vs. Solutions)

| **Pain Point** | **Solution** |
|----------------|--------------|
| **Update compliance rules required coding** | Rules are editable directly in Excel, enabling flexible changes without IT involvement. |
| **Separate systems per finance sector** | Each finance sector (banking, insurance, funds, asset management, treasury) have its own compliance system. The project structure and method are **generic across the finance sector**, so one framework works everywhere. |
| **Thresholds and buffers hidden in code** | Thresholds and buffers are defined in Excel and displayed transparently in the dashboard without code change, so executives can adjust rules and instantly see the impact. |
| **Audit preparation was burdensome** | Preparing evidence for regulators required extensive manual documentation. Automated reports and a simplified process create a transparent audit trail with thresholds and classifications visible row‑by‑row. |
| **Manual reporting was slow** | Reports had to be compiled manually, which was time‑consuming. In this project, each finance sector gets its own compliance report generated automatically with a single run — ensuring relevance without cross‑sector confusion. |

---

## 📂 Deliverable Structure
```
auto_comp/
│  create_folder.exe        → Generates full folder structure
│  run_dash.exe             → Applies rules, generates reports, launches dashboard
│  README.md                → Business overview
│  Operation_Guideline.docx → Detailed workflow and compliance operation steps
│
├─data_excel/               → Finance sector datasets
├─rules_excel/              → Compliance rules
└─reports/                  → Output compliance reports

```

📄 For full workflow and evidence details, refer to Operation_Guideline.docx.

---