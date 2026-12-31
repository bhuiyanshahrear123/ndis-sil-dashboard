# NDIS SIL Participants Dashboard (Power BI)

An interactive Power BI report showing how the number of NDIS participants with Supported Independent Living (SIL) funding has changed across Australia, by state and service district, from March 2019 to September 2026.

![Dashboard screenshot](dashboard.png)

## Key findings

- **Growth has almost stopped.** Annual growth fell from almost 18% in early 2023 to 0.85% in the year to September 2026.
- **There are 36,918 participants** in the districts reported, up 310 in a year.
- **The flat national figure hides local change.** Of the 64 districts with at least 100 participants, 20 grew by 2% or more and 16 shrank by 2% or more.
- **Fastest growing:** North Metro, WA (+12.4%), TAS South East (+10.7%) and Brimbank Melton, VIC (+10.3%).
- **Falling fastest:** Murray and Mallee, SA (-7.1%), TAS South West (-7.0%) and Eastern Adelaide, SA (-6.1%).
- **Three states hold 75% of participants:** NSW 33.3%, VIC 21.6% and QLD 20.1%.

These figures show what changed. The data does not show why.

## What I did

**Power Query**
- Converted text dates such as `30SEP2026` to real dates
- Replaced hidden counts (`<11`) with null
- Removed districts labelled "Other"

**DAX measures**
- Participants, Annual Growth %, Quarterly Growth %, Annual Change
- Share of National %
- Trend, Growing Districts, Declining Districts

Each quarter is a snapshot, so adding quarters together would count the same people more than once. The main measure uses only the latest date in the current selection:

```dax
Participants =
VAR d = MAX(SIL[Report Date])
RETURN CALCULATE(SUM(SIL[PrtcpntCnt]), SIL[Report Date] = d)
```

**Trend labels**

| Label | Rule |
|---|---|
| Growing | Annual growth of 2% or more |
| Declining | Annual fall of 2% or more |
| Steady | Between the two |
| Small district | Fewer than 100 participants, where a few people can cause a large percentage change |

The 2% and 100-participant cut-offs are my own choices, not official definitions.

## Data notes

- Counts below 11 are hidden in the source, so totals are slightly understated.
- December 2020 is missing from the source, so the lines are drawn across that gap.
- Victoria shows a temporary dip in September 2020, which may be a reporting issue.
- In December 2021, Sydney fell sharply while South Western Sydney rose, which may reflect a boundary change.
- The counts show people with SIL funding in their current plan, not where they live or how much support they use.

## Files

| File | Description |
|---|---|
| `ndis-sil-dashboard.pbix` | Power BI report. Open it with Power BI Desktop. |
| `SIL_participants_data.csv` | Original source data |
| `dashboard.png` | Screenshot of the report |

## Data source and licence

SIL participants data, National Disability Insurance Agency, data to 30 September 2026.
Source: https://dataresearch.ndis.gov.au/datasets/participant-datasets
Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

© National Disability Insurance Scheme Agency 2013

Changes made: `<11` counts and "Other" districts were excluded, and growth and trend measures were added.

This is an independent practice project. It is not affiliated with or endorsed by the NDIA.
