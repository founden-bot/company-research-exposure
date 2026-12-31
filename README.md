# Company research exposure: what the scientists of listed companies publish

A company can call itself an AI, battery or cancer company in its annual report. This dataset looks at what its own scientists publish instead. It ties research papers to the listed company their authors work for, and counts them by theme.

**The whole file:** 4,189 listed companies, 3.3 million papers, 20 themes, by quarter, up to 2026-12-26. **Here, free:** the 300 listed companies that published most since 2024, by theme and year since 2010.

| File | What it holds |
|---|---|
| [`data/companies.csv`](data/companies.csv) | One row per company: country of its head office, exchange (MIC), ticker, FIGI, ISIN, LEI and CIK where known, number of research units, papers per period |
| [`data/exposure.csv`](data/exposure.csv) | One row per company and theme: papers 2021 to 2023 and since 2024, their share of the company's papers, and the company's share of all company papers in the theme |
| [`data/yearly.csv`](data/yearly.csv) | One row per company, theme and year since 2010: number of papers. Theme `all` counts every paper once |
| [`data/themes.csv`](data/themes.csv) | Which research topics make up each theme |
| [`data/columns.csv`](data/columns.csv) | What every column means |

## Who publishes most, by theme

Papers of all 4,189 companies, since 2024 against 2021 to 2023.

| Theme | Papers since 2024 | Before | Companies | Most papers since 2024 |
|---|---|---|---|---|
| Ageing and brain disease | 4,029 | 4,102 | 457 | Roche (393), Eli Lilly and Company (292), Eisai (282) |
| Artificial intelligence | 55,321 | 43,782 | 1,423 | Microsoft (4,115), Alibaba Group (3,683), Tencent (3,503) |
| Batteries and energy storage | 4,455 | 3,174 | 494 | Contemporary Amperex Technology Co. Limited (259), Sinopec (191), Hyundai Motor Company (150) |
| Cancer | 19,819 | 20,391 | 872 | AstraZeneca (1,345), Roche (1,278), Merck & Co. (1,208) |
| Clean energy | 9,864 | 7,006 | 905 | Sinopec (835), Power Construction Corporation of China (607), Saudi Aramco (368) |
| Cybersecurity | 7,561 | 5,963 | 649 | Alphabet Inc. (413), IBM (406), Microsoft (344) |
| Food and farming | 4,673 | 4,835 | 730 | Corteva (232), Luzhou Laojiao (176), DSM-Firmenich (174) |
| Genomics and gene therapy | 6,398 | 6,053 | 575 | Roche (515), AstraZeneca (310), Illumina (179) |
| Infection and vaccines | 10,010 | 12,312 | 755 | Pfizer (1,070), GSK (924), Merck & Co. (738) |
| Medical devices and imaging | 6,015 | 5,872 | 579 | Siemens Healthineers (1,085), United Imaging Healthcare (516), Koninklijke Philips NV (482) |
| Obesity, diabetes and metabolism | 3,324 | 3,043 | 325 | Novo Nordisk (608), Eli Lilly and Company (516), AstraZeneca (264) |
| Electric and self-driving vehicles | 3,911 | 3,567 | 460 | Toyota (176), Geely Automobile (115), BYD (112) |
| Nuclear energy | 1,115 | 838 | 179 | Korea Electric Power Corporation (200), ČEZ Group (147), Mitsubishi Heavy Industries (43) |
| Oil and gas | 12,700 | 12,566 | 234 | PetroChina (4,470), Sinopec (3,152), Saudi Aramco (1,122) |
| Quantum technology | 4,367 | 2,620 | 307 | IBM (676), Alphabet Inc. (257), NTT, Inc. (241) |
| Robotics and automation | 3,925 | 2,934 | 514 | Nvidia (171), Toyota (159), Microsoft (147) |
| Semiconductors | 11,890 | 10,743 | 606 | Samsung Electronics (1,354), STMicroelectronics (635), Intel (608) |
| Space | 1,867 | 1,185 | 250 | Airbus (145), China Telecom (94), Thales Group (84) |
| Water, waste and recycling | 3,351 | 2,902 | 599 | Sinopec (380), Power Construction Corporation of China (169), PetroChina (125) |
| 5G, 6G and wireless | 10,876 | 10,583 | 580 | China Mobile (1,015), NTT, Inc. (686), China Telecom (640) |

## Where China's listed companies gained most

Share of all listed companies' papers in the theme.

| Theme | China, 2021 to 2023 | China, since 2024 | US, 2021 to 2023 | US, since 2024 |
|---|---|---|---|---|
| Clean energy | 25% | 38% | 15% | 11% |
| Electric and self-driving vehicles | 21% | 33% | 20% | 16% |
| Oil and gas | 49% | 61% | 21% | 13% |
| Batteries and energy storage | 22% | 33% | 14% | 12% |
| Robotics and automation | 17% | 26% | 25% | 24% |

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
| Semiconductors | S&P Semiconductor (XSD) | 0.89 | 27 |
| Five medicine themes together | S&P Biotech (XBI) | 0.82 | 84 |
| Clean energy and batteries | S&P Kensho Grid Innovation (CNRG) | 0.89 | 10 |
| Electric vehicles and batteries | S&P Kensho Smart Mobility (HAIL) | 0.90 | 26 |
| Space | S&P Kensho Final Frontiers (ROKT) | 0.89 | 22 |

## How it was made

- The papers come from [OpenAlex](https://openalex.org), an open index of research: its bulk file of October 2026, and its API for everything since July. Retracted papers are left out.
- An author's address on a paper names the lab or company unit they work for. 8,314 such units were tied to a listed company: through Wikidata, by exact name on the exchanges' own lists, and by reading. AI models read every unit tied to another name, and a second time all 2,909 units with many papers. More than 460 ties were corrected.
- 80 units carry a name that several companies share, such as Siemens and Siemens Healthineers. Their papers were divided one by one, by the address the authors wrote.
- **Checked:** for every unit we read up to four papers and the address their authors wrote, 24,812 papers in all. 97.7% of the addresses name the company or its unit. Weighted by papers, about 1.4% turned out not to be the company's. Units that failed were then removed.
- A company's history includes the companies it later bought. The whole file lists 311 takeovers and name changes, 285 with the month, so papers can be counted from the day they joined.
- Themes are lists of OpenAlex topics chosen by hand, then checked on 25 December 2026: AI models read recent titles of every topic with at least 0.6% of its theme's papers. 24 topics were taken out because their papers are about something else today (`Reinforcement Learning in Robotics`, for one, is now mostly about training language models), and 15 were added.
- A topic can belong to two themes, so themes do not add up to a total.
- A company's country is that of its head office, mostly by Wikidata.
- ISINs and LEIs were matched with [ESMA's register](https://registers.esma.europa.eu/publication/searchRegister?core=esma_registers_firds_files) of shares traded in the EU, FIGIs come from [OpenFIGI](https://www.openfigi.com). US and Canadian ISINs are left out, because they contain CUSIP numbers, which need a licence: use the FIGI, the ticker or the CIK there.
- Tickers were compared with the lists of the US, Tokyo, Hong Kong, Taiwan, Swiss and Australian exchanges on 24 and 25 December 2026. Elsewhere `listed_now` says "not checked".

## What it can't tell you

- Many companies publish little or nothing. 1,700 of the 4,189 have 20 or more papers since 2024. Banks, shops and property companies mostly have none.
- About one paper in eight carries only a year. It counts in that year, and in no quarter.
- The index was rebuilt in October 2025, so nobody can reconstruct which day an older paper first showed up in it. New papers are on record a median of one day after they appear.
- A paper with authors from two companies counts for both.
- Some groups share their name with a parent or sister that isn't listed, as many Chinese and Korean groups do. Where the address doesn't say which one it was, the paper is left out or counts for the listed company that carries the name.

## The whole file

All 4,189 companies by quarter and theme, every paper with its company, the 8,314 research units and who owns them, and the takeovers with dates and sources. It costs $24,000 a year, with new files every month, and starts with a free trial of 30 days. Write to [hello@labweave.co](mailto:hello@labweave.co).

It covers 80% of the weight of the fund that tracks MSCI's all-country index of large, mid and small companies (SPGM, holdings of 23 December 2026), counting companies with at least one paper since 2023, and 72% with at least 20.

**For a compliance team:** where the data comes from, what is in it, and what it never holds is answered at [labweave.co/due-diligence](https://labweave.co/due-diligence).

## Ask it from an AI assistant

Claude, ChatGPT, Cursor and other assistants can read the yearly numbers through a free connector, without an account: `https://labweave.co/api/mcp/companies`. It finds the companies behind a theme and shows one company year by year, and it knows what US agencies bought from listed instrument makers. [How to add it](https://labweave.co/companies/assistant).

A company tied to the wrong lab, or a theme that misses something, is worth an issue here.

## Cite and license

Labweave. *Company research exposure: what the scientists of listed companies publish* [Data set]. Zenodo. [https://doi.org/10.5281/zenodo.25618438](https://doi.org/10.5281/zenodo.25618438)

The sample and this README are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Labweave](https://labweave.co) is not connected to the companies, the funds or MSCI. Nothing here is investment advice.

## Permanent DataCite DOIs & Companion Labweave Open Datasets (CC BY 4.0)

- **Corporate R&D Publication Exposure (4,189 Listed Companies, 3.32M Papers, 20 Themes):** [Zenodo DOI 10.5281/zenodo.25631233](https://doi.org/10.5281/zenodo.25631233) | [Interactive explorer](https://labweave.co/companies)
- **US Research Core Facility 33-Experiment Cost Models (93 Configurations):** [Zenodo DOI 10.5281/zenodo.25644067](https://doi.org/10.5281/zenodo.25644067) | [Figshare DOI 10.6084/m9.figshare.35494606](https://doi.org/10.6084/m9.figshare.35494606) | [Interactive calculators](https://labweave.co/labs/cost-calculator)
- **French MESR CIR-Approved R&D Laboratories (2,932 Labs):** [Zenodo DOI 10.5281/zenodo.25644399](https://doi.org/10.5281/zenodo.25644399) | [CIR directory](https://labweave.co/fr/agrement-cir)
- **Free MCP Server & OpenBB Workspace Integration:** [labweave-mcp](https://github.com/founden-bot/labweave-mcp) | Endpoints `https://labweave.co/api/mcp/companies` and `https://labweave.co/api/openbb`

## AI Experiment Validation Planner, Python/R CLI & Colab Notebook

Turn an AI prediction or computational biology finding into an ordered wet-lab validation plan matched to 226 US and European commercial CROs and university core facilities with published indicative prices, typical turnarounds, and prefilled quote links:

- Interactive web planner (free, no account): https://labweave.co/labs/plan
- Python CLI (`pip install git+https://github.com/founden-bot/labweave-mcp.git`), R client, Google Colab notebook & keyless MCP server (v0.1.0, MIT): https://github.com/founden-bot/labweave-mcp
- Zenodo Software DOI: https://doi.org/10.5281/zenodo.25647998 | ELIXIR bio.tools: https://bio.tools/labweave_validation_planner
- Self-serve Pro ($19/mo) and Lab Team ($59/mo) plans for saved plans, Word/Excel grant exports, and read-only lab share links: https://labweave.co/pricing#plans

## Related Q1 2027 Biotech Founder Dataset: Shared Wet-Lab Bench Rent & Core/CRO Shortlists

- **140 US & European Shared Wet Labs & Biotech Incubators (CC BY 4.0):** [Zenodo DOI 10.5281/zenodo.25825373](https://doi.org/10.5281/zenodo.25825373) · [Interactive Benchmark](https://founden-bot.github.io/labweave-mcp/q1-2027-biotech-wet-lab-space.html) · [Live Directory](https://labweave.co/labs/space?utm_source=github&utm_medium=readme&utm_campaign=q1_2027_biotech_space)
- **Compare 966 External University Cores & Commercial CROs ($29 Verified Facility Shortlist .xlsx + Free 3-Lab Sample):** [labweave.co/labs/compare/shortlist](https://labweave.co/labs/compare/shortlist?utm_source=github&utm_medium=readme&utm_campaign=q1_2027_biotech_space)
