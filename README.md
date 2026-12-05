# Multi-Supplier TCO Optimiser

**Question:** if a buyer needs 10,000 units a year and has four suppliers, how should the order be split to minimise real cost while keeping supply risk under control?

**Answer:** the cheapest sticker price is not the cheapest supplier. After freight, tariffs and defect costs are included, the optimal split costs **$992,235 a year, 6.0% less than an equal split**. The risk rules themselves (a 60% cap per supplier and a 10% backup minimum) cost about **5.6%** compared with sole-sourcing the cheapest vendor.

> All supplier data is illustrative, built to practise the method. These are not real vendor quotes.

## Model overview
![TCO model: assumptions, supplier table and optimised allocation](images/tco-model.png)
*Excel model with Solver result. Supplier data is illustrative.*

## Approach
1. **True TCO per unit** for each supplier: base price + freight + tariff + quality risk cost (base price x defect rate x a 1.5x penalty multiplier).
2. **Optimisation** in Excel Solver (Simplex LP): minimise total annual spend, subject to allocations summing to 100%, no supplier above 60%, and no supplier below 10%.
3. **Benchmarks:** compare the result with an equal split and with buying everything from the lowest-sticker-price vendor.
4. **Cost of resilience:** isolate how much each risk rule adds to the bill.
5. **Sensitivity analysis:** read Solver's reduced costs and allowable ranges to see how robust the plan is.

## Key findings
| Supplier | Country | Sticker price | True TCO/unit | Allocation |
|---|---|---|---|---|
| Vendor A | China | $80 (lowest) | $100.00 | 20% |
| Vendor B | Malaysia | $88 | $93.96 (lowest) | 60% |
| Vendor C | Germany | $105 | $118.58 | 10% |
| Vendor D | USA (Non-FTA) | $90 | $109.90 | 10% |

| Strategy | Annual spend |
|---|---|
| **Optimised portfolio** | **$992,235** |
| Equal split | $1,056,088 (optimised saves $63,853, 6.0%) |
| 100% Vendor A (lowest sticker price) | $1,000,000 (optimised saves $7,765) |
| 100% Vendor B (lowest TCO, single source) | $939,600 |

- **Sticker price misleads.** Vendor A is cheapest to buy from but only 2nd on TCO, because its 10% defect rate and $8 freight add $20 per unit.
- **Resilience has a price.** Against sole-sourcing Vendor B ($939,600), the optimised plan costs $52,635 (5.6%) more: $46,595 from the 10% backup minimum and $6,040 from the 60% cap. Almost all of the premium is the cost of keeping every supplier active, not the cap.
- **The plan is robust.** Vendor B's reduced cost is -$60,400, so each extra point of cap would save only about $604. Vendor A stays in the mix unless its cost falls by more than $60,400 or rises by more than $99,000.

## How to use the workbook
- **TCO Model** sheet: change the inputs in the Assumptions block (demand, cap, defect multiplier, minimum allocation) or the supplier table. TCO, spend and the cost-of-resilience block update automatically.
- Run **Data > Solver** to re-optimise. The Solver constraints are linked to the assumption cells.
- **Sensitivity Report** sheet: Solver's output for the current solution.

## Limitations and next steps
- Costs are linear and static. There are no volume discounts, minimum order quantities, lead times or currency moves.
- One defect multiplier is applied to all vendors; in practice it would be set per category from claims data.
- Tariffs assume a single buyer country.
- Next: replace the illustrative inputs with real quotes, and add a scenario where one supplier is disrupted to stress-test the allocation.

**Tools:** Excel (structured table references, Solver, sensitivity analysis).
### Files Included
* `TCO_Supplier_Optimiser.xlsx` — Full TCO calculation model, executive summary chart, and Excel Solver Sensitivity Report.
