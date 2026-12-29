# UAT-ST-001 — Stock turnover metrics
@BABOK Related: UAT-ST-001, UC-ST-001, BR-ST-001, FR-ST-001-001, FR-ST-001-002
Status: Draft — not executed
Module: ksf_FA_StockTurnover
Environment: FA 2.4.19 + ksf_FA_StockTurnover, MySQL
## Use Cases
- `ksf_FA_StockTurnover/ProjectDcs/UC/UC-ST-001-track-turnover.md`
## Test Cases
### UAT-ST-001-001-days-of-inventory
**Given** stock moves history,
**When** nightly_recalc runs,
**Then** days of inventory (QOH / ADC) is stored per item.
### UAT-ST-001-002-consumption-trends
**Given** moving consumption,
**When** metrics are recalculated,
**Then** consumption trends (rising/falling/stable) are detected per item.
## Relationships
**Parent:** `ksf_FA_StockTurnover/ProjectDcs/UC/UC-ST-001-track-turnover.md`
**Requirements covered:** BR-ST-001, FR-ST-001-001, FR-ST-001-002
**Tests:** _none_
