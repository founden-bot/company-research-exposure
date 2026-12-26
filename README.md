# Company research exposure: what the scientists of listed companies publish


![Where public companies accelerated R&D publishing across 20 themes](https://raw.githubusercontent.com/founden-bot/company-research-exposure/main/charts/theme-rankings-20.png)

A company can call itself an AI, battery or cancer company in its annual report. This dataset looks at what its own scientists publish instead. It ties research papers to the listed company their authors work for, and counts them by theme.

**The whole file:** 3,550 listed companies, 3.0 million papers, 20 themes, by quarter, up to 2026-12-25. **Here, free:** the 300 listed companies that published most since 2024, by theme and year since 2010.

| File | What it holds |
|---|---|
| [`data/companies.csv`](data/companies.csv) | One row per company: country of its head office, exchange (MIC), ticker, FIGI, ISIN, LEI and CIK where known, number of research units, papers per period |
| [`data/exposure.csv`](data/exposure.csv) | One row per company and theme: papers 2021 to 2023 and since 2024, their share of the company's papers, and the company's share of all company papers in the theme |
| [`data/yearly.csv`](data/yearly.csv) | One row per company, theme and year since 2010: number of papers. Theme `all` counts every paper once |
| [`data/themes.csv`](data/themes.csv) | Which research topics make up each theme |
| [`data/columns.csv`](data/columns.csv) | What every column means |

## Who publishes most, by theme

Papers of all 3,550 companies, since 2024 against 2021 to 2023.

| Theme | Papers since 2024 | Before | Companies | Most papers since 2024 |
|---|---|---|---|---|
| Ageing and brain disease | 3,461 | 3,425 | 366 | Roche (346), Eli Lilly and Company (286), Eisai (281) |
| Artificial intelligence | 53,166 | 42,207 | 1,211 | Microsoft (4,107), Alibaba Group (3,679), Tencent (3,500) |
| Batteries and energy storage | 3,828 | 2,713 | 419 | Contemporary Amperex Technology Co. Limited (259), Sinopec (190), General Motors (147) |
| Cancer | 17,841 | 18,220 | 714 | AstraZeneca (1,343), Roche (1,255), Merck & Co. (1,166) |
| Clean energy | 8,450 | 5,966 | 743 | Sinopec (832), Power Construction Corporation of China (607), Saudi Aramco (367) |
| Cybersecurity | 7,295 | 5,677 | 591 | Alphabet Inc. (412), IBM (404), Microsoft (344) |
| Food and farming | 3,657 | 3,667 | 598 | Corteva (230), Luzhou Laojiao (176), BASF (167) |
| Genomics and gene therapy | 5,661 | 5,266 | 470 | Roche (482), AstraZeneca (308), Illumina (178) |
| Infection and vaccines | 8,739 | 10,725 | 604 | Pfizer (1,062), GSK (832), Merck & Co. (717) |
| Medical devices and imaging | 5,530 | 5,397 | 500 | Siemens Healthineers (1,044), United Imaging Healthcare (515), Koninklijke Philips NV (440) |
| Obesity, diabetes and metabolism | 3,094 | 2,805 | 269 | Novo Nordisk (585), Eli Lilly and Company (506), AstraZeneca (264) |
| Electric and self-driving vehicles | 3,627 | 3,320 | 401 | Toyota (164), Geely Automobile (115), BYD (112) |
| Nuclear energy | 850 | 630 | 142 | Korea Electric Power Corporation (164), ČEZ Group (143), Mitsubishi Heavy Industries (42) |
| Oil and gas | 12,551 | 12,416 | 206 | PetroChina (4,466), Sinopec (3,129), Saudi Aramco (1,122) |
| Quantum technology | 3,966 | 2,373 | 281 | IBM (643), Alphabet Inc. (256), NTT, Inc. (241) |
| Robotics and automation | 3,471 | 2,628 | 453 | Nvidia (171), Microsoft (147), Toyota (143) |
| Semiconductors | 11,071 | 9,945 | 525 | Samsung Electronics (1,339), STMicroelectronics (633), Intel (597) |
| Space | 1,543 | 978 | 222 | Airbus (109), China Telecom (94), Thales Group (84) |
| Water, waste and recycling | 2,832 | 2,437 | 494 | Sinopec (379), Power Construction Corporation of China (169), PetroChina (125) |
| 5G, 6G and wireless | 10,222 | 9,855 | 519 | China Mobile (1,014), NTT, Inc. (680), China Telecom (640) |

## Where China's listed companies gained most

Share of all listed companies' papers in the theme.

| Theme | China, 2021 to 2023 | China, since 2024 | US, 2021 to 2023 | US, since 2024 |
|---|---|---|---|---|
| Oil and gas | 49% | 61% | 21% | 13% |
| Batteries and energy storage | 22% | 33% | 15% | 13% |
| Clean energy | 26% | 37% | 15% | 12% |
| Electric and self-driving vehicles | 21% | 32% | 21% | 17% |
| Robotics and automation | 17% | 27% | 27% | 26% |

China includes Hong Kong. Huawei and other companies without a listing are not in the file, so these are shares of what listed companies publish.

## Two tests

**Do companies that publish more grow more?** We tied the papers to the yearly accounts of 734 companies in the EU's R&D scoreboard, 7,995 company-years from 2005 to 2023, and compared each company with others of its sector in the same year.

| | Papers that year | Sales, next year | R&D spending, next year |
|---|---|---|---|
| Fifth whose papers grew most | +47% | +6.2% | +6.9% |
| Fifth whose papers fell most | -27% | +4.7% | +4.7% |

These are middle values. Against their sector, the two groups are 2.8 points of sales growth and 3.3 points of R&D growth apart. The link stays when a company's own last three years of growth are taken into account (t 4.0 for sales, t 3.7 for R&D). What the test did **not** find matters as much: no link with next year's market value, no proven link for US companies taken alone, and a rising share of one theme predicted nothing by itself. The link also runs the other way: companies that grow publish more later.

**Do the themes find the right companies?** We took five theme funds and asked how well a company's share of papers in the theme separates the fund's holdings from other US-listed companies. 0.5 is a coin toss, 1 is perfect. Only companies with at least 20 papers since 2020 count, and the funds' holdings are those of 23 December 2026.

| Our theme | Fund | Score | Holdings compared |
|---|---|---|---|
| Semiconductors | S&P Semiconductor (XSD) | 0.90 | 24 |
| Five medicine themes together | S&P Biotech (XBI) | 0.82 | 79 |
| Clean energy and batteries | S&P Kensho Grid Innovation (CNRG) | 0.89 | 10 |
| Electric vehicles and batteries | S&P Kensho Smart Mobility (HAIL) | 0.85 | 25 |
| Space | S&P Kensho Final Frontiers (ROKT) | 0.91 | 20 |

## How it was made

- The papers come from [OpenAlex](https://openalex.org), an open index of research: its bulk file of October 2026, and its API for everything since July. Retracted papers are left out.
- An author's address on a paper names the lab or company unit they work for. 6,655 such units were tied to a listed company: through Wikidata, by exact name on the exchanges' own lists, and by reading. AI models read every unit tied to another name, and a second time all 2,909 units with many papers. More than 460 ties were corrected.
- 73 units carry a name that several companies share, such as Siemens and Siemens Healthineers. Their papers were divided one by one, by the address the authors wrote.
- **Checked:** for every unit we read up to four papers and the address their authors wrote, 24,812 papers in all. 97.7% of the addresses name the company or its unit. Weighted by papers, about 1.4% turned out not to be the company's. Units that failed were then removed.
- A company's history includes the companies it later bought. The whole file lists 299 takeovers and name changes, 272 with the month, so papers can be counted from the day they joined.
- Themes are lists of OpenAlex topics chosen by hand, then checked on 25 December 2026: AI models read recent titles of every topic with at least 0.6% of its theme's papers. 24 topics were taken out because their papers are about something else today (`Reinforcement Learning in Robotics`, for one, is now mostly about training language models), and 15 were added.
- A topic can belong to two themes, so themes do not add up to a total.
- A company's country is that of its head office, mostly by Wikidata.
- ISINs and LEIs were matched with [ESMA's register](https://registers.esma.europa.eu/publication/searchRegister?core=esma_registers_firds_files) of shares traded in the EU, FIGIs come from [OpenFIGI](https://www.openfigi.com). US and Canadian ISINs are left out, because they contain CUSIP numbers, which need a licence: use the FIGI, the ticker or the CIK there.
- Tickers were compared with the lists of the US, Tokyo, Hong Kong, Taiwan, Swiss and Australian exchanges on 24 and 25 December 2026. Elsewhere `listed_now` says "not checked".

## What it can't tell you

- Many companies publish little or nothing. 1,393 of the 3,550 have 20 or more papers since 2024. Banks, shops and property companies mostly have none.
- About one paper in eight carries only a year. It counts in that year, and in no quarter.
- The index was rebuilt in October 2025, so nobody can reconstruct which day an older paper first showed up in it. New papers are on record a median of one day after they appear.
- A paper with authors from two companies counts for both.
- Some groups share their name with a parent or sister that isn't listed, as many Chinese and Korean groups do. Where the address doesn't say which one it was, the paper is left out or counts for the listed company that carries the name.

## Free AI assistant connector (MCP)

Query the yearly figures for 1,364 listed companies (and US federal lab instrument spending by listed maker) directly from Claude, ChatGPT, or Cursor with no account:

- **Endpoint (streamable HTTP):** `https://labweave.co/api/mcp/companies`
- **Official MCP Registry:** `co.labweave/stocks-company-research`
- **Setup guide and sample questions:** [labweave.co/companies/assistant](https://labweave.co/companies/assistant)

The connector returns yearly totals only. The quarterly series, all 3,550 companies, individual papers, and share identifiers stay in the licensed file.

## OpenBB Workspace

Load both institutional apps directly inside OpenBB Workspace with one custom data source URL:

- **Custom backend URL:** `https://labweave.co/api/openbb`
- **Apps included:** `Listed Company Research by Theme` (20 themes, 1,364 active listed companies, yearly trends, theme splits, and research units) and `Lab Instrument Purchases by Maker`
- **Authentication:** No key required for summary tables; pass a trial or licence key in `X-API-KEY` to unlock licensed download links and quarterly purchase tables

## The whole file

All 3,550 companies by quarter and theme, every paper with its company, the 6,655 research units and who owns them, and the takeovers with dates and sources. It costs $24,000 a year, with new files every month, and starts with a free trial of 30 days at [labweave.co/companies](https://labweave.co/companies#whole-file) or by writing to [hello@labweave.co](mailto:hello@labweave.co). Answers to the FISD Data Provider Due Diligence Questionnaire (sources, licences, robots.txt, personal data, inside information, and AI checks) are at [labweave.co/due-diligence](https://labweave.co/due-diligence).

It covers 80% of the weight of the fund that tracks MSCI's all-country index of large, mid and small companies (SPGM, holdings of 23 December 2026), counting companies with at least one paper since 2023, and 72% with at least 20.

A company tied to the wrong lab, or a theme that misses something, is worth an issue here.

## Cite and license

Labweave. *Company research exposure: what the scientists of listed companies publish* [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.25618438](https://doi.org/10.5281/zenodo.25618438)

The sample and this README are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Labweave](https://labweave.co) is not connected to the companies, the funds or MSCI. Nothing here is investment advice.

## Related Labweave open data and registries

- [Compare labs across 44 experiments (pricing, turnaround, accepted samples)](https://labweave.co/labs/compare)
- [Q1 2027 Lab Pricing Summary (Zenodo DOI 10.5281/zenodo.25637917)](https://doi.org/10.5281/zenodo.25637917)
- [ELIXIR bio.tools Lab Comparator (labweave_lab_comparator)](https://bio.tools/labweave_lab_comparator)
- [FAIRsharing open database record (9566)](https://fairsharing.org/9566)
- [OpenBB Workspace, MCP & Federal Instrument Data Engineering Guide (Hashnode)](https://labweave.hashnode.dev/benchmarking-public-biotech-and-life-science-r-d-pipelines-with-openbb-workspace-mcp-and-federal-instrument-data)
- [Querying Live Core Facility Prices & Company R&D via MCP (DEV.to)](https://dev.to/labweave/querying-live-research-core-facility-prices-and-listed-company-rd-pipelines-via-mcp-no-api-key-535c)
- [32 Interactive Experiment Cost Calculators](https://labweave.co/labs/cost-calculator)

## Listings

- **mcpservers.org (Company Research):** https://mcpservers.org/servers/labweave-co-companies-assistant

## Theme Research Rankings (All 20 Themes)
- [Cancer Drug Stocks](https://labweave.co/blog/cancer-drug-stocks-research) · [Genomics & Gene Therapy](https://labweave.co/blog/genomics-gene-therapy-stocks-research) · [Obesity Drugs](https://labweave.co/blog/obesity-drug-stocks-research) · [Alzheimer's Drugs](https://labweave.co/blog/alzheimers-drug-stocks-research) · [AI Drug Discovery](https://labweave.co/blog/ai-drug-discovery-stocks-research) · [Vaccines & Infectious Disease](https://labweave.co/blog/vaccines-infectious-disease-stocks-research) · [Medtech & Medical Imaging](https://labweave.co/blog/medtech-medical-device-stocks-research)
- [Semiconductors](https://labweave.co/blog/semiconductor-stocks-research) · [Quantum Computing](https://labweave.co/blog/quantum-computing-stocks-research) · [Robotics](https://labweave.co/blog/robotics-stocks-research) · [Cybersecurity](https://labweave.co/blog/cybersecurity-stocks-research) · [5G & 6G Wireless](https://labweave.co/blog/5g-6g-wireless-stocks-research) · [Space & Satellites](https://labweave.co/blog/space-satellite-stocks-research)
- [Batteries & Energy Storage](https://labweave.co/blog/battery-energy-storage-stocks-research) · [Clean Energy](https://labweave.co/blog/clean-energy-stocks-research) · [Nuclear & Fusion](https://labweave.co/blog/nuclear-energy-stocks-research) · [EV & Self-Driving](https://labweave.co/blog/ev-self-driving-stocks-research) · [Agritech & Food Science](https://labweave.co/blog/agritech-food-science-stocks-research) · [Water & Recycling](https://labweave.co/blog/water-recycling-stocks-research) · [Oil & Gas](https://labweave.co/blog/oil-gas-energy-stocks-research)
