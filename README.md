# Agricultural Capital Budgeting - John Deere 4020 Investment Analysis

**Course:** AGEC 330 - Financial Management in Agriculture  
**Primary tool:** Microsoft Excel  
**Project type:** Capital budgeting, financing, after-tax cash-flow analysis, and financial feasibility

## Project overview

This repository documents an eight-year capital-budgeting model evaluating the purchase of a used **John Deere 4020 propane tractor** for a family farming operation.

The analysis treats the tractor as an operating investment rather than simply an equipment purchase. The model compares ownership against continued custom hire and incorporates acquisition cost, operating hours, fuel, repairs, insurance, housing, financing, depreciation tax shields, interest tax effects, major repairs, and terminal value.

The project was developed as a formal investment proposal intended to support a lender/investor-style decision.

## What the model demonstrates

- structured Excel financial modeling;
- input-driven assumptions;
- capital budgeting using NPV and IRR;
- after-tax cash-flow construction;
- depreciation and depreciation tax shields;
- loan amortization and interest tax effects;
- nominal terminal-value treatment;
- operating-cost and avoided-cost analysis;
- payback interpretation;
- debt-service feasibility reasoning;
- risk and sensitivity framing;
- model auditing and internal consistency checks.

## Workbook architecture

The original model is included as:

`model/John_Deere_4020_Capital_Budgeting_Model.xlsx`

The workbook contains seven purpose-built worksheets:

1. **Inputs**
2. **Ops_Calc**
3. **Loan**
4. **Depreciation**
5. **Cash_Flows**
6. **PV_Metrics**
7. **Audit**

This separation makes the project useful as a portfolio example because assumptions, operating economics, financing, taxes, cash flows, valuation, and model checks are not mixed into one worksheet.

## Base-case investment

The submitted analysis assumes:

- Purchase price: **$25,000**
- Transportation: **$800**
- Capitalized reconditioning: **$1,500**
- Total initial basis: **$27,300**
- Planning horizon: **8 years**
- Annual use: **360 hours**
- Avoided custom hire: **$95/hour**
- Propane use: **4.8 gallons/hour**
- Initial propane price: **$2.25/gallon**
- Nominal salvage value: **$17,000**
- Marginal tax rate: **21%**
- After-tax discount rate: **6.32%**
- Debt financing: **80%**
- Loan rate: **8%**
- Loan term: **5 years**

## Reported results

| Metric | Submitted result |
|---|---:|
| NPV | $121,891.74 |
| IRR | 83% |
| Annuity equivalent | $19,878.28/year |
| Simple payback | ~1.2 years |
| Approximate DSCR discussed in report | ~4.8x |

The project therefore recommends proceeding with the investment under the submitted base-case assumptions.

## Cash-flow profile

![Reported Annual Project Cash Flows](figures/annual_cash_flow_profile.png)

The chart above is a portfolio visualization created from the annual project cash flows reported in the written proposal.

## Main economic driver

The largest modeled benefit is **avoided custom hire**:

`360 annual hours × $95/hour = $34,200`

The model then subtracts ownership operating costs such as fuel, routine repairs, insurance, housing, and major repairs while adding relevant tax shields.

## Repository structure

```text
5_agricultural-capital-budgeting/
├── README.md
├── LICENSE_REPOSITORY_DOCS.txt
├── .gitignore
├── model/
│   ├── John_Deere_4020_Capital_Budgeting_Model.xlsx
│   └── README.md
├── figures/
│   ├── annual_cash_flow_profile.png
│   └── README.md
├── report/
│   ├── John_Deere_4020_Investment_Analysis_Public_Summary.docx
│   └── README.md
├── outputs/
│   ├── annual_cash_flows_reported.csv
│   ├── base_case_assumptions_reported.csv
│   ├── base_case_metrics_reported.csv
│   └── README.md
├── docs/
│   ├── PROJECT_SUMMARY.md
│   ├── METHODOLOGY_SUMMARY.md
│   ├── MODEL_MAP.md
│   ├── REPRODUCIBILITY_NOTES.md
│   └── GITHUB_UPLOAD_GUIDE.md
└── reference/
    └── README.md
```

## Reproducibility status

**Strong portfolio artifact; final assumption-source audit still recommended.**

The original Excel model is retained and the written proposal documents how the model is intended to work. The final portfolio reconciliation pass should add source documentation for important market assumptions and verify that every public metric is calculated consistently from the workbook.

See `docs/REPRODUCIBILITY_NOTES.md`.

## Suggested GitHub description

> Excel-based agricultural capital-budgeting model evaluating a John Deere 4020 tractor investment using after-tax cash flows, NPV, IRR, depreciation tax shields, loan amortization, terminal value, and financial-feasibility analysis.

## Suggested topics

`excel` `capital-budgeting` `financial-modeling` `npv` `irr` `agricultural-finance` `cash-flow-analysis` `loan-amortization` `sensitivity-analysis` `investment-analysis`

## Privacy and authorship

The original written course submission contains a university identification number and is therefore not included in the public repository package.

The Excel financial model and public repository documentation are presented as Michael Shannon's academic project work.

## Disclaimer

This repository documents an academic capital-budgeting exercise. It is not lending advice, tax advice, equipment valuation advice, or a recommendation to purchase a specific tractor.
