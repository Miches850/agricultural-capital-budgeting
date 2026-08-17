# Reproducibility Notes

Repository 5 contains the original Excel financial model and enough written documentation to explain the submitted analysis. Several items should still be audited during the final portfolio-wide correction pass.

## 1. External assumption sourcing

The proposal uses market/operating assumptions such as:
- $25,000 tractor purchase price;
- $95/hour custom-hire rate;
- $2.25/gallon propane;
- 4.8 gallons/hour fuel consumption;
- 6% routine repair rate;
- 0.8% insurance;
- $17,000 salvage value;
- major repair amounts.

The final repository should document where these assumptions came from or label them explicitly as scenario assumptions.

## 2. Sensitivity analysis is largely qualitative in the written proposal

The paper discusses how NPV responds to utilization, purchase price, fuel, repairs, and salvage value, but the public materials do not presently include a formal sensitivity table or tornado/scenario output.

A final revision should add an Excel sensitivity table or scenario matrix.

## 3. DSCR is described as an approximate derived measure

The report says the workbook does not contain an explicit DSCR sheet and derives an approximate 4.8x measure from existing figures.

If DSCR remains in the public README, add an explicit formula and clarify the precise numerator used. Alternatively, add a dedicated debt-service coverage calculation to the workbook.

## 4. Nominal versus real wording needs one final consistency review

The report describes the analysis as nominal and notes that the base case holds some prices constant in real terms.

The final version should clearly state whether inflation is actually modeled in the workbook. Do not describe a cash-flow stream as fully nominal if operating prices are not escalated.

## 5. Initial outlay vs. financing perspective

The project describes 80% debt / 20% equity financing, but the reported project cash-flow sequence begins with the full $27,300 investment outlay.

This can be appropriate for an unlevered project NPV, but it should be distinguished from equity cash flow.

The final pass should clearly separate:
- project/investment cash flow;
- debt financing cash flow;
- equity cash flow.

## 6. Tax treatment of salvage value

The report states that the $17,000 nominal salvage value becomes a $13,430 after-tax terminal cash flow because the sale is above remaining book value.

Recheck the tax basis and formula in the workbook during final reconciliation.

## 7. Headline metric verification

Before making the repository final/public, verify directly from the workbook:
- NPV = approximately $121,891.74
- IRR = approximately 83%
- annuity equivalent = approximately $19,878.28
- annual payment = approximately $5,469.97
- after-tax terminal value = approximately $13,430

## Recommended publication position

This is already a strong Excel financial-modeling portfolio artifact.

The correction pass should focus on assumption documentation, sensitivity presentation, leverage/equity-vs-project cash-flow clarity, and final metric verification rather than rebuilding the project from scratch.
