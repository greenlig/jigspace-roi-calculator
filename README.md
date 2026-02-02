# Training ROI Calculator

A lead-generation micro-tool for JigSpace that helps manufacturers calculate potential savings from switching to 3D visual training.

## Features

- **Clean, modern UI** — Tailwind CSS, responsive, professional
- **Research-backed assumptions** — Boeing, Lockheed Martin, University of Maryland studies
- **Travel cost & environmental impact** — Accounts for eliminated training travel expenses + CO₂ emissions reduction
- **Clear value breakdown** — Time-to-competency, error reduction, turnover, travel savings
- **ROI metrics** — Payback period, % return, productivity gain
- **Built-in credibility** — Proof points from aerospace/manufacturing + academic research

## Inputs

1. Employees trained annually
2. Average hourly wage
3. Time to competency (weeks)
4. Training hours per employee
5. Travel requirement (checkbox with sub-inputs)
   - Training events per employee/year
   - Average trip cost
   - Average trip distance (miles)
6. Error/rework rate (%)
7. Annual turnover rate (%)

## Outputs

- Total annual savings potential
- Time-to-competency savings (with weeks reduced)
- Error reduction savings
- Turnover cost savings
- Travel elimination savings (if applicable)
- Environmental impact reduction (CO₂ tons saved, cars-off-road equivalent)
- ROI percentage
- Payback period
- Productivity gain %

## Updated Assumptions (Research-Backed)

| Factor | Value | Source |
|--------|-------|--------|
| Time-to-competency reduction | 50% | Conservative (Boeing achieved 75%) |
| Error reduction | 33% | Boeing 3D training benchmark |
| Retention improvement | 15% | Industry average for better onboarding |
| Training cost/hour | $72 | ATD 2024 ($1,254 ÷ 17.4 hours) |
| Travel elimination | 80% | Conservative for remote 3D training |
| Average trip cost | $1,425 | Industry business travel benchmark |
| Replacement cost | 50% of salary | HR industry standard |

## Usage

Just open `index.html` in a browser. No build step required.

For production:
1. Host on JigSpace subdomain (e.g., `roi.jig.space`)
2. Add analytics tracking
3. Connect CTA to CRM/demo booking
4. Consider adding email capture for detailed report

## Recent Updates (v2.0)

✅ **Added travel cost component** — Major differentiator for distributed manufacturers  
✅ **Updated to conservative ATD 2024 benchmarks** — More credible assumptions  
✅ **Added University of Maryland 3D learning research** — Academic credibility  
✅ **4-card breakdown layout** — Better visual hierarchy  

## Next Steps

- [ ] Add industry selector (manufacturing, datacenter, aerospace)
- [ ] Create shareable results URLs  
- [ ] Add email capture for PDF report
- [ ] Connect to HubSpot/CRM
- [ ] A/B test headlines
- [ ] Consider compliance training module (OSHA, safety certs)

---

Built overnight by Jace ⚡ | 2026-01-31
