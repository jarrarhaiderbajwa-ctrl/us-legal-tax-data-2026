# U.S. Legal and Tax Data 2026 (50 states + DC)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25162711.svg)](https://doi.org/10.5281/zenodo.25162711)

Free, machine-readable 2026 tax and legal rules for every U.S. state and DC, in JSON and CSV.

This is the data behind the free calculators at **[LawCalculators.com](https://lawcalculators.com/)**: the [income tax calculator](https://lawcalculators.com/income-tax-calculator/), [paycheck calculator](https://lawcalculators.com/paycheck-calculator/), [child support calculator](https://lawcalculators.com/child-support-calculator/), [car accident calculator](https://lawcalculators.com/car-accident-calculator/) and [estate tax calculator](https://lawcalculators.com/estate-tax-calculator/).

## Files

| File | What it contains |
|---|---|
| [`data/federal-2026.json`](data/federal-2026.json) | 2026 federal brackets (single, MFJ, HOH), standard deductions, senior deduction, capital gains thresholds, FICA rates and Social Security wage base, 401(k)/IRA limits, gift and estate exemptions, AMT, IRS interest rates |
| [`data/state-income-tax-2026.json`](data/state-income-tax-2026.json) | 2026 single-filer income tax brackets, deductions and personal credits for all 50 states + DC |
| [`data/state-income-tax-brackets-2026.csv`](data/state-income-tax-brackets-2026.csv) | Same brackets as a flat CSV, one row per bracket |
| [`data/state-employee-payroll-taxes-2026.csv`](data/state-employee-payroll-taxes-2026.csv) | Employee-paid state payroll taxes: SDI/TDI, paid family and medical leave, WA Cares, employee unemployment shares, with rates, wage caps and statutes |
| [`data/state-legal-and-tax-rules-2026.csv`](data/state-legal-and-tax-rules-2026.csv) | Per state: top income tax rate, sales tax, average local sales tax, effective property tax, transfer tax, child support guideline model, alimony statute, comparative fault rule, estate tax exemption |
| [`data/car-accident-fault-rules-by-state-2026.csv`](data/car-accident-fault-rules-by-state-2026.csv) | Contributory / comparative negligence rule for each state, the fault bar, worked examples and the statute |
| [`data/estate-inheritance-tax-by-state-2026.csv`](data/estate-inheritance-tax-by-state-2026.csv) | 2026 state estate tax exemptions and rates, and inheritance tax rates |
| [`data/take-home-pay-by-state-2026.csv`](data/take-home-pay-by-state-2026.csv) | 2026 take-home pay on $40,000, $60,000 and $100,000 salaries (single filer) in every state, with state income tax, state payroll deductions and rank. Write-up: [Take-Home Pay by State 2026](https://lawcalculators.com/blog/take-home-pay-by-state-2026/) |

Brackets use `over` / `up_to` / `rate`; `up_to: null` means no upper limit. Rates are decimals (`0.0575` = 5.75%).

## Quick example

```python
import json
fed = json.load(open("data/federal-2026.json"))
print(fed["standard_deduction"]["single"])        # 16100
states = json.load(open("data/state-income-tax-2026.json"))["states"]
print(states["CA"]["brackets"][-1])               # {'over': 1000000, 'up_to': None, 'rate': 0.133}
```

## Sources

Checked December 2026 against: IRS Rev. Proc. 2025-32, P.L. 119-21, IRS Notice 2025-67, the SSA 2026 contribution and benefit base, Tax Foundation 2026 state income tax brackets (updated for 2026 laws including GA H.B. 463, SC H. 4216 and WV S.B. 392), Tax Foundation state sales tax rates (July 1, 2026), state revenue department estate and inheritance tables, state statutes cited in each row, and IRS Rev. Rul. 2026-15 and 2026-25.

## Limitations

- State brackets are for **single filers**. Some states use different joint-filer brackets, phase-outs or credits that are simplified here.
- Local income taxes (NYC, Yonkers, Maryland counties, Ohio and Pennsylvania municipalities, etc.) are not included.
- Child support and alimony columns name the guideline model or statute; they are not full guideline tables.
- This is general information, not legal or tax advice. Verify against the official source before relying on any figure.

Found an error? Open an issue or email contact@lawcalculators.com.

## License and attribution

Data licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use it for any purpose, including commercially, if you credit:

> Source: [LawCalculators.com](https://lawcalculators.com/) U.S. Legal and Tax Data 2026

## Citation

```
LawCalculators.com (2026). U.S. Legal and Tax Data 2026 (50 states + DC). https://lawcalculators.com/
```


## Cite

Bajwa, J. H. (2026). *U.S. Legal and Tax Reference Data 2026* (v1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25162711
