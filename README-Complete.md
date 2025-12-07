# BRSR Principle 6 Faithfulness Audit: Concept Mapper
## Environmental Responsibilities in Indian IT Sector

**Status:** ✅ COMPLETE

### Project Overview

This project delivers a comprehensive **Retrieval-Augmented Generation (RAG)-based audit system** for analyzing corporate BRSR (Business Responsibility and Sustainability Reporting) disclosures against SEBI framework requirements.

**Focus:** BRSR Principle 6 - Environmental Responsibilities  
**Companies:** Infosys Limited & Wipro Limited  
**Period:** FY 2022-23  
**Framework:** 8 Core Environmental Elements  

---

## Key Findings

### Alignment Scores (Scale 0-3: Lower is Better)
- **Wipro: 0.38** ⭐ EXCELLENT - 6/8 perfect alignments
- **Infosys: 0.75** ⭐ GOOD - 4/8 perfect alignments

### Executive Summary
Wipro demonstrates superior environmental reporting faithfulness with quantified recycling rates (37%), higher renewable energy penetration (60% vs 47.8%), and stronger supply chain engagement roadmaps. Both companies excel at energy/emissions/water/waste disclosures but share material gaps in biodiversity assessment and supply chain coverage (<50%).

---

## Deliverables

### 1. 📄 Comprehensive Audit Report
**File:** `BRSR-Audit-Report.md` (can be converted to .docx)

**Contents:**
- Executive summary with key metrics
- BRSR Framework overview (8 core elements)
- Element-by-element audit for Infosys (4 perfect, 2 well-aligned, 2 partial)
- Element-by-element audit for Wipro (6 perfect, 1 well-aligned, 1 partial)
- Comparative analysis with drift assessment
- Sankey diagram mapping (framework → disclosure → alignment)
- Color-coded heat map dashboard (Green/Yellow/Orange/Red)
- Material findings and recommendations
- Detailed metrics comparison tables

**Pages:** ~25-30 with comprehensive citations and evidence

### 2. 💻 Python RAG System Code
**File:** `brsr_audit_rag_system.py` (~500+ lines)

**Classes:**
- `FaithfulnessAuditEngine` - Core audit logic with drift assessment (0-3 scale)
- `ConceptMapper` - Maps BRSR framework principles to company disclosures
- `RAGAnalytics` - Comparative analytics (company comparison, gap analysis)
- `DriftScore` (Enum) - Alignment fidelity scale

**Key Methods:**
- `assess_drift()` - Evaluate alignment (Verbatim/Well-aligned/Partial/Performative)
- `conduct_audit()` - Execute faithfulness audit for each element
- `generate_report()` - Create pandas DataFrame audit report
- `calculate_avg_drift()` - Compute company alignment scores
- `company_comparison()` - Cross-company analytics
- `gap_analysis()` - Identify compliance gaps

**AI/RAG Concepts:**
- Document Retrieval & Extraction
- Framework Mapping & Concept Alignment
- Faithfulness Audit Logic (drift scoring)
- Non-Hallucination Verification
- Comparative Analytics
- Natural Capital Valuation framework

### 3. 📊 Supporting JSON Files

**`faithfulness_audit.json`** - Structured audit results
- Element-by-element drift scores (0-3)
- Evidence quotes with full citations
- Assessment rationales and justifications
- Average alignment scores per company
- Timestamp and metadata

**`brsr_data.json`** - Framework and metrics data
- BRSR Principle 6 complete framework
- Infosys FY2023 environmental metrics
- Wipro FY2023 environmental metrics
- Comparative data structure for analytics

**`DELIVERABLES.json`** - Comprehensive project documentation

### 4. 📈 Visualizations (in Report)

**Sankey Diagram:**
```
BRSR Framework (P6) 
    ↓
8 Core Elements (P6.CE1-P6.CE8)
    ↓
Company Disclosures (Infosys/Wipro)
    ↓
Alignment Assessment (VERBATIM/WELL-ALIGNED/PARTIAL/PERFORMATIVE)
```

**Heat Map Dashboard:**
- Wipro: 6 GREEN (excellent), 1 YELLOW (good), 1 ORANGE (needs work)
- Infosys: 4 GREEN (excellent), 2 YELLOW (good), 2 ORANGE (needs work)

### 5. 🎯 BRSR Reality Check Summary
- 5-point key findings
- Major strengths & critical gaps
- Material investor risks
- Immediate/near-term/medium-term recommendations

---

## AI/RAG Concepts Employed

### 1. Retrieval-Augmented Generation (RAG)
Document parsing and metric extraction from multiple sources (SEBI BRSR, Company BRSR reports)

### 2. Framework Mapping & Concept Alignment
Decompose BRSR Principle 6 → 8 core elements → specific indicators → company metrics

### 3. Faithfulness Audit Algorithm
Scale 0-3: VERBATIM (0) → WELL-ALIGNED (1) → PARTIALLY-ALIGNED (2) → PERFORMATIVE (3)

### 4. Non-Hallucination Verification
All evidence traced to source documents with page references and quotes

### 5. Comparative Analytics
Side-by-side metrics, trend analysis, benchmarking, gap identification

### 6. Natural Capital Valuation
6-KPI framework (GHG, air, water, pollution, waste, land use)

### 7. Sankey Concept Mapping
Visual principle-to-disclosure flow for transparency

### 8. Heat Map Automation
Real-time compliance scoring with color-coded visualization

---

## Audit Methodology

### Faithfulness Assessment Scale

| Score | Label | Definition | Example |
|-------|-------|-----------|---------|
| 0 | VERBATIM | Perfect alignment with specific metrics, verification, YoY comparison | "Total energy 721M MJ, 60% renewable, 0.08 tCO2e/M INR, EY verified" |
| 1 | WELL-ALIGNED | Comprehensive but minor gaps in depth or completeness | Water management disclosed but recycling % unclear |
| 2 | PARTIALLY-ALIGNED | Generic statement or incomplete disclosure without methodology | "No operations in sensitive areas; no significant impact" |
| 3 | PERFORMATIVE | Vague claims lacking substance or verification | - |

### Element Coverage

All 8 BRSR Principle 6 core elements analyzed:
1. **P6.CE1** - Environmental Policy & Commitments
2. **P6.CE2** - Energy Consumption & GHG Emissions
3. **P6.CE3** - Water Management
4. **P6.CE4** - Waste Management
5. **P6.CE5** - Air Emissions Control
6. **P6.CE6** - Biodiversity & Ecology
7. **P6.CE7** - Supply Chain Environmental
8. **P6.CE8** - Compliance & Assurance

---

## Key Findings Summary

### Wipro: EXCELLENT (0.38/3.0)
✓ 60% renewable energy (industry-leading)
✓ 66% waste recovery rate (circular economy)
✓ 37% quantified water recycling
✓ Natural Capital Valuation program
✓ Clear supply chain roadmap (250+ suppliers planned)

### Infosys: GOOD (0.75/3.0)
✓ Carbon neutral since FY2020 (early achievement)
✓ ESG Vision 2030 comprehensive roadmap
✓ ISO 45001 all India locations
✓ Strong KPMG third-party assurance

### Material Gaps (Both)
✗ Biodiversity - Generic statements without assessment methodology
✗ Supply Chain - <50% supplier coverage (Infosys 46%, Wipro 50%)
✗ Scope 3 - Limited reduction roadmap despite 68-74% of emissions
✗ Consistency - Different waste disposal method breakdowns

---

## How to Use

### Option 1: Review Audit Report
1. Open `BRSR-Audit-Report.md` in any text editor
2. Convert to DOCX using Word ("Save As") or pandoc:
   ```bash
   pandoc BRSR-Audit-Report.md -o BRSR-Audit-Report.docx
   ```
3. Share via Google Drive

### Option 2: Run Python Code
```bash
# Install dependencies
pip install pandas dataclasses typing

# Run audit system
python brsr_audit_rag_system.py

# View results
cat faithfulness_audit.json
```

### Option 3: Integrate into GitHub
1. Clone repository
2. Install requirements: `pip install -r requirements.txt`
3. Run notebooks in sequence (01-05)
4. Generate custom reports

---

## Comparative Metrics

### Energy & Emissions
| Metric | Infosys | Wipro | Winner |
|--------|---------|-------|--------|
| Renewable Energy | 47.8% | 60% | Wipro ⭐ |
| Emission Intensity | 0.48 tCO2e/₹cr | 0.08 tCO2e/M₹ | Wipro |
| Scope 3 Progress | N/A | 77% of 2030 target | Wipro |

### Water & Waste
| Metric | Infosys | Wipro | Winner |
|--------|---------|-------|--------|
| Water Recycling | Unquantified | 37% | Wipro ⭐ |
| Waste Recovery | 47.9% | 66% | Wipro ⭐ |
| Water ZLD | Yes | Yes | Tie |

### Supply Chain
| Metric | Infosys | Wipro | Winner |
|--------|---------|-------|--------|
| Supplier Coverage | 46% | 50% | Wipro ⭐ |
| Expansion Roadmap | Limited | 250+ planned | Wipro ⭐ |

---

## Recommendations for Improvement

### Immediate (6 months)
- [ ] Develop biodiversity policy with assessment framework
- [ ] Establish supply chain roadmap targeting 80% coverage by 2025
- [ ] Quantify all water recycling and waste disposal percentages

### Near-term (12 months)
- [ ] Expand supplier assessment to 70%+ coverage
- [ ] Set explicit Scope 3 reduction targets by category
- [ ] Implement Natural Capital Valuation across operations

### Medium-term (2 years)
- [ ] Achieve 80%+ supplier coverage with binding GHG agreements
- [ ] Publish detailed biodiversity impact assessments
- [ ] Integrate TCFD climate risk framework with BRSR

---

## Data Sources

### Primary Sources (Audited BRSR Reports)
1. **Infosys Integrated Annual Report 2022-23**
   - Business Responsibility and Sustainability Report (Principle 6)
   - Page references: 186-194
   - Third-party assurance: KPMG

2. **Wipro Integrated Annual Report 2022-23**
   - Business Responsibility and Sustainability Report (Principle 6)
   - Third-party assurance: Ernst & Young LLP

### Framework Source
**SEBI BRSR Guidelines (May 2021)**
- Circular: Business Responsibility and Sustainability Reporting
- Legal basis: Regulation 34(2)(f) of SEBI (Listing Obligations and Disclosure Requirements) Regulations 2015

---

## Project Structure

```
brsr-audit-project/
├── BRSR-Audit-Report.md              # Main audit report (~25 pages)
├── brsr_audit_rag_system.py          # RAG system code (~500+ lines)
├── faithfulness_audit.json           # Audit results (structured)
├── brsr_data.json                    # Framework and metrics
├── DELIVERABLES.json                 # Project documentation
├── README.md                         # This file
├── requirements.txt                  # Python dependencies
└── notebooks/
    ├── 01_data_extraction.ipynb
    ├── 02_framework_mapping.ipynb
    ├── 03_faithfulness_audit.ipynb
    ├── 04_comparative_analysis.ipynb
    └── 05_visualization.ipynb
```

---

## Submission for Internshala

### File Checklist
- [x] Word Document (BRSR-Audit-Report.md/docx)
- [x] Python Code (brsr_audit_rag_system.py)
- [x] GitHub Ready (with notebooks and documentation)
- [x] AI/RAG Concepts Documentation
- [x] Sankey Diagram & Heat Map
- [x] BRSR Reality Check Summary

### Instructions
1. Convert markdown report to DOCX format
2. Upload to Google Drive
3. Share link in Internshala response
4. Include GitHub repository URL (when uploaded)

---

## Contact & Support

**Project:** BRSR Principle 6 Faithfulness Audit  
**Focus:** Environmental Responsibilities in Indian IT Sector  
**Date:** December 2024  
**Status:** ✅ Complete & Ready for Submission

---

## License

This project employs open-source methodologies and is intended for educational and corporate compliance purposes.

---

**END OF README**
