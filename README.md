# Men and women aged 30 to 39 who are single, never married, living alone or not living in a couple, by local area: Denmark, Ireland, the Netherlands, Czechia, England and Wales, Germany and France

Version 2.0, 28 November 2026 (version 1.0, published the same day, had the first five tables). Prepared by Sugarfar (https://sugarfar.com). Contact: press@sugarfar.com

## What this is

Seven tables built from official statistics, one from each of seven national statistics offices. For each local area included, each table gives the number of men and women aged 30 to 39 in one marital status or living arrangement group and the number of men for every 100 women in that group. For comparison, most tables also give the same ratio for all men and women aged 30 to 39 (in England and Wales and in France, all who live in households); the German table gives the ratio for never-married people instead.

All counts come from the national statistics offices. The ratios and percentages are our own calculation from those counts. The statistics offices have not checked or endorsed this dataset.

## Who made this

Sugarfar is a sugar dating site. The tables were put together from the statistics offices' own counts. They contain no figures about Sugarfar members.

## Important: the seven tables measure different things

Each statistics office counts a different group, so **the figures cannot be compared between countries.**

| File | Country | Group counted | Type of measure | Reference date | Local areas |
|---|---|---|---|---|---|
| dk-kommuner.csv | Denmark | "Enlige" (single): adults who are not part of a couple under Statistics Denmark's family rules | living arrangement | 1 January 2026 | 95 municipalities |
| ie-county.csv | Ireland | Never married | legal marital status | Census 2022 (3 April 2022) | 30 county and city areas |
| nl-gemeenten.csv | Netherlands | Living alone or lone parent (our label: "zonder partner in huis", without a partner in the home) | living arrangement | 1 January 2026 | 336 municipalities |
| cz-tabulka-orp.csv | Czechia | Never married ("svobodný / svobodná") | legal marital status | Census 2021 (midnight of 26 to 27 March 2021) | 206 territories |
| gb-tabel.csv | England and Wales | Not living in a couple | living arrangement | Census 2021 (21 March 2021) | 317 local authorities |
| de-tabelle-kreise.csv | Germany | Living alone (main figure); never married (second figure, ratio only) | living arrangement; legal marital status | Census 2022 (15 May 2022) | 400 districts |
| fr-tableau-territoires.csv | France | Not in a couple ("ne vivant pas en couple") | living arrangement | Census RP2023 (surveys 2021 to 2025, results brought to 1 January 2023) | 100 departments, 129 communes |

- **Never married is not the same as living without a partner.** Many never-married people live with a partner, and many people who live without a partner have been married. The Irish and Czech tables, and the second German figure, count a legal marital status. The main German figure and the tables for Denmark, the Netherlands, England and Wales, and France count living arrangements.
- The five living arrangement measures also follow different rules. For example, adults who live with their parents count as single in Denmark, are left out in the Netherlands, count as not living in a couple in England and Wales and as not in a couple in France, and are not counted as living alone in Germany. Living alone is the narrowest of the five: lone parents and people who share a home with others are not counted.
- None of the seven shows whether a person has an unmarried partner who lives somewhere else. The last two columns of gb-tabel.csv show only the share who are married or in a civil partnership and do not live with their spouse or partner.
- The reference dates range from March 2021 to January 2026, and the local areas are different kinds of units of very different sizes.

The tables describe counts. They do not explain them.

## Method (all seven tables)

- Ages 30 to 39 are built from each office's own age groups: single years 30 to 39 added up in Denmark, the ten-year band 30 to 39 as published in Germany, and the five-year groups 30 to 34 and 35 to 39 added up elsewhere.
- "Men per 100 women" is the number of men divided by the number of women, times 100. Every ratio and percentage is rounded once, from the raw counts (for France, from INSEE's unrounded weighted estimates), with halves rounded up. Ratios are whole numbers; percentages have one decimal place unless stated.
- Area rows are sorted by the exact (unrounded) main figure, highest first. The national total is in the last row (in gb-tabel.csv it comes after the region rows and before a final note row). In de-tabelle-kreise.csv and fr-tableau-territoires.csv each level is sorted separately and the total rows come last.
- Some very small areas are left out, as listed below for each country. The national totals include them. No district is left out in Germany. In France no department in INSEE's table is left out; the table does not cover Mayotte, and only communes with at least 50,000 people in households are listed.
- All counts were downloaded from the offices' own data services on 28 November 2026.

## Files

All files are UTF-8 text with Windows line endings (CRLF). Column names are in the language of each country's statistics; the English meaning is given below.

### dk-kommuner.csv (Denmark)

Comma-separated, no BOM. 95 municipalities and a total row "Hele landet" (whole country). Sorted by the 2026 ratio of single men to single women.

| Column | Meaning |
|---|---|
| kommune | Municipality, as named by Statistics Denmark (for example "Nordfyns", "Vesthimmerlands") |
| enlige_maend_30_39_2026 | Men aged 30 to 39 in the family type "Enlige mænd" (Single men) on 1 January 2026 |
| enlige_kvinder_30_39_2026 | Women aged 30 to 39 in the family type "Enlige kvinder" (Single women) on 1 January 2026 |
| enlige_maend_pr_100_enlige_kvinder_2026 | Single men per 100 single women, 2026 |
| enlige_maend_pr_100_enlige_kvinder_2016 | Single men per 100 single women on 1 January 2016, same table |
| alle_maend_30_39_2026 | All men aged 30 to 39 in the table (all family types), 2026 |
| alle_kvinder_30_39_2026 | All women aged 30 to 39 in the table (all family types), 2026 |
| alle_maend_pr_100_kvinder_2026 | All men per 100 women aged 30 to 39, 2026 |

- Source: Statistics Denmark (Danmarks Statistik), Statbank table FAM100N, "Adults 1. January by region, family type, number of persons in the family, number of children in the family, sex, age and time", https://statistikbanken.dk/FAM100N. Figures for 1 January 2026, published 13 February 2026.
- Definition: "Enlige" (single) is Statistics Denmark's family type for adults who are not part of a couple under the statistics' rules. Couples are married couples, registered partners, unmarried couples with a child in common, and unmarried couples of opposite sex with an age difference of less than 15 years who are the only adults at the address. Lone parents and adults who live with their parents count as single, and so may some people who live with a partner.
- Left out: Læsø, Samsø and Fanø (fewer than 50 single women aged 30 to 39 each) and Christiansø (not a municipality). The "Hele landet" row is the sum of all 99 areas in the table, so it includes all four.
- The 2016 ratio for Ærø rests on 42 single women and should be read with care.

### ie-county.csv (Ireland)

Comma-separated, no BOM. 30 county and city areas and a total row "State". Sorted by the 2022 share of never-married people. Percentages are written with a % sign.

| Column | Meaning |
|---|---|
| area | County and city area, as in the CSO table (some combine a city and its county, for example "Cork City and Cork County") |
| people_30_39_census_2022 | All people aged 30 to 39, Census 2022 |
| never_married_30_39_census_2022 | Of whom never married |
| pct_never_married_2022 | Share never married, Census 2022 |
| pct_never_married_2016 | Share never married, Census 2016 |
| pct_never_married_2011 | Share never married, Census 2011 |
| never_married_men_30_39_2022 | Never-married men aged 30 to 39, 2022 |
| never_married_women_30_39_2022 | Never-married women aged 30 to 39, 2022 |
| never_married_men_per_100_never_married_women | Never-married men per 100 never-married women, 2022 |
| all_men_30_39_2022 | All men aged 30 to 39, 2022 |
| all_women_30_39_2022 | All women aged 30 to 39, 2022 |
| all_men_per_100_women | All men per 100 women aged 30 to 39, 2022 |

- Source: Central Statistics Office (CSO), Census of Population 2022, Summary Results, table FY008B (population by detailed marital status, county and city, sex and age group), published 30 May 2023, https://data.cso.ie. The same table gives Census 2016 and Census 2011 for the same areas.
- Definition: "never married" is the category "Single" in the CSO's detailed marital status. In the census, "single" means never married. It does not show whether a person has a partner or lives with one.
- The CSO counts people where they were on census night (the de facto population), so visitors are included and residents who were abroad on census night are not.
- No area is left out. The 30 areas add up exactly to the State row.

### nl-gemeenten.csv (Netherlands)

Comma-separated, no BOM. 336 municipalities and a total row "Nederland". Sorted by the ratio of men to women without a partner in the home.

| Column | Meaning |
|---|---|
| gemeente | Municipality (CBS name; "'s-Gravenhage" is written "Den Haag", and bracketed tags are removed except in "Bergen (L.)" and "Bergen (NH.)") |
| mannen_30_39_zonder_partner_in_huis_2026 | Men aged 30 to 39 without a partner in the home, 1 January 2026 |
| vrouwen_30_39_zonder_partner_in_huis_2026 | Women aged 30 to 39 without a partner in the home, 1 January 2026 |
| mannen_per_100_vrouwen | Men per 100 women in that group |
| alle_mannen_30_39_2026 | All men aged 30 to 39 in private and institutional households |
| alle_vrouwen_30_39_2026 | All women aged 30 to 39 in private and institutional households |
| alle_mannen_per_100_vrouwen | All men per 100 women aged 30 to 39 |

- Source: Statistics Netherlands (CBS), StatLine table 86411NED "Huishoudens; personen naar geslacht, leeftijd en regio, 1 januari", https://opendata.cbs.nl. Reference date 1 January 2026. Age groups "30 tot 35 jaar" and "35 tot 40 jaar".
- Definition: "zonder partner in huis" (without a partner in the home) is our label for the sum of two CBS household positions: "Alleenstaande" (living alone, which includes people who share an address with others but keep their own household) and "Ouder in eenouderhuishouden" (lone parent). People who live with their parents, people whom CBS counts as "other household members" (for example someone who shares a household with a brother or sister) and people in institutions are not in this group. CBS notes that people who live alone may have a relationship with, or even be married to, someone they do not live with.
- Left out: Ameland, Baarle-Nassau, Renswoude, Rozendaal, Schiermonnikoog and Vlieland (fewer than 50 men or fewer than 50 women in the group). The "Nederland" row is the CBS national total and includes them.

### cz-tabulka-orp.csv (Czechia)

Semicolon-separated, UTF-8 with BOM (so it opens correctly in Czech Excel), decimal comma in the percentage columns. 206 territories and a total row "Česko". Sorted by the ratio of never-married men to never-married women.

| Column | Meaning |
|---|---|
| Území (správní obvod ORP nebo Praha) | Territory: one of the 205 administrative districts of municipalities with extended powers (SO ORP), or the capital city of Prague |
| Kraj | Region |
| Svobodní muži 30 až 39 let | Never-married men aged 30 to 39 |
| Svobodné ženy 30 až 39 let | Never-married women aged 30 to 39 |
| Svobodných mužů na 100 svobodných žen | Never-married men per 100 never-married women |
| Všichni muži 30 až 39 let | All men aged 30 to 39 (all marital statuses, including not stated) |
| Všechny ženy 30 až 39 let | All women aged 30 to 39 (all marital statuses, including not stated) |
| Mužů na 100 žen (všichni) | All men per 100 women aged 30 to 39 |
| Podíl svobodných mužů (%) | Never-married men as a share of all men aged 30 to 39 |
| Podíl svobodných žen (%) | Never-married women as a share of all women aged 30 to 39 |
| Muži v zařízeních (všechny věkové skupiny) | Men of all ages living in institutions in the territory |
| Ženy v zařízeních (všechny věkové skupiny) | Women of all ages living in institutions in the territory |

- Source: Czech Statistical Office (ČSÚ), Population and Housing Census 2021 (reference moment midnight of 26 to 27 March 2021), DataStat (https://data.csu.gov.cz) datasets SLDOBM01 "Population by age, sex and marital status/registered partnership" and SLDZOB11 "Population by housing arrangement and sex". Population by usual residence.
- Definition: "svobodný / svobodná" is the legal marital status never married: people who have never married and never entered a registered partnership. Divorced and widowed people are not included. It does not show whether a person has a partner or lives with one.
- The counts include people who live in institutions such as hostels, care homes, children's homes and prisons. The last two columns, from SLDZOB11, show how many men and women of all ages live in institutions in each territory, because a large institution can move the ratio in a small territory.
- Marital status was not stated for about 0.7% of people aged 30 to 39 nationally (about 2.0% in Prague and 1.7% in Brno). They are in the "all" columns but not in the never-married columns.
- No territory is left out. In DataStat, yearly figures on marital status by age are published only for Czechia as a whole; for individual territories the 2021 census is the latest source.

### gb-tabel.csv (England and Wales)

Comma-separated, UTF-8 with BOM. 317 local authority areas, 10 region rows ("Region: ..."), a total row "England and Wales", and a last row with a text note in the first column only. The local authority rows are sorted by the ratio of men to women not living in a couple, and the region rows follow in alphabetical order. Percentages have one decimal place, except the last two columns, which are whole per cent. The last two columns are empty in the region rows. In the "England and Wales" row they are calculated from the 317 areas.

| Column | Meaning |
|---|---|
| Local authority area (2023 boundaries) | Lower tier local authority, 2023 boundaries |
| Region | Region of England, or Wales |
| Men aged 30 to 39 not living in a couple | Men aged 30 to 39 in households who are not living in a couple |
| Women aged 30 to 39 not living in a couple | The same for women |
| Men per 100 women (not living in a couple) | Men per 100 women in that group |
| Women per 100 men (not living in a couple) | Women per 100 men in that group |
| All men aged 30 to 39 in households | All men aged 30 to 39 in households |
| All women aged 30 to 39 in households | All women aged 30 to 39 in households |
| Men per 100 women (all in households) | All men per 100 women aged 30 to 39 in households |
| Women per 100 men (all in households) | All women per 100 men aged 30 to 39 in households |
| Men not living in a couple (%) | Share of men aged 30 to 39 in households not living in a couple |
| Women not living in a couple (%) | The same for women |
| Of the men not in a couple: married or civil partnered, living apart (%) | Share of those men who are married or in a civil partnership but do not live with their spouse or partner |
| Of the women not in a couple: married or civil partnered, living apart (%) | The same for women |

- Source: Office for National Statistics (ONS), Census 2021 for England and Wales (Census Day 21 March 2021), "Create a custom dataset" service: all usual residents, area type "2023 Lower tier local authorities", variables Sex, "Age (B) (18 categories)" and "Living arrangements (5 categories)". The last two columns use "Living arrangements (11 categories)".
- Definition: "Not living in a couple" is the census term for people in a household who do not live with a spouse, civil partner or cohabiting partner. They may be single, separated, divorced, widowed, or married or in a civil partnership with a partner who lives elsewhere, and they include lone parents and adults who live with their parents or with housemates.
- Only people in households are counted. People in communal establishments, such as student halls of residence, armed forces bases, care homes and prisons, are not included.
- The ONS does not publish this breakdown for the Isles of Scilly. The region rows come from the ONS table for regions, and the "England and Wales" row is the sum of the 10 regions, so it includes the Isles of Scilly. For that reason, and because the ONS makes small adjustments to census tables to protect confidentiality, the 317 areas add up to 40 fewer men and 32 fewer women not living in a couple than the "England and Wales" row, and to 160 fewer men and 85 fewer women in the "all in households" columns.
- The 11-category table has slightly different counts for the same reason, so only shares from it are used.
- Census 2021 was taken during the coronavirus pandemic. The ONS says this had some effect on living arrangements, for example on the number of adults living with their parents.
- Scotland and Northern Ireland hold their own censuses and are not included.

### de-tabelle-kreise.csv (Germany)

Semicolon-separated, UTF-8 with BOM. 400 districts, then the 16 Länder (states), then a total row "Deutschland". Within each level the rows are sorted by the exact ratio of men to women living alone, highest first. Ratios are whole numbers.

| Column | Meaning |
|---|---|
| Ebene | Level: "Kreis" (district), "Land" (state) or "Deutschland" (Germany) |
| Kreis, kreisfreie Stadt oder Land | Name of the district or state. For districts the type follows in brackets, taken from the Federal Statistical Office's list of districts (Gemeindeverzeichnis, 31 December 2024): Landkreis (251), kreisfreie Stadt (97), Kreis (42), Stadtkreis (9) or Regionalverband (1). Names are shortened from the Zensus database (for example "Suhl, Stadt" is written "Suhl (kreisfreie Stadt)"). Berlin and Hamburg appear both as a district and as a Land, with the same figures. Bremen is the name of both a city district and a Land; the Land also includes Bremerhaven, so the two rows differ |
| Männer je 100 Frauen (alleinlebend) | Men per 100 women among people aged 30 to 39 living alone |
| Alleinlebende Männer, 30 bis 39 Jahre | Men aged 30 to 39 living alone |
| Alleinlebende Frauen, 30 bis 39 Jahre | Women aged 30 to 39 living alone |
| Ledige Männer je 100 ledige Frauen | Never-married men per 100 never-married women aged 30 to 39 |

- Source: Statistical Offices of the Federation and the Länder (Statistische Ämter des Bundes und der Länder), Census 2022 (Zensus 2022, reference date 15 May 2022), Zensus database, https://ergebnisse.zensus2022.de. Two tables, both for the age band 30 to 39 and the 400 districts (Landkreise and kreisfreie Städte) on their boundaries of 15 May 2022:
  - Main figure, living alone: table 1000A-3112 "Persons: Age (10-year age bands)/Age (5 age categories) - Sex - Type of private household (by living arrangement)", people in private households.
  - Second figure, never married: table 1000A-3002 "Persons: Age (10-year age bands) - Marital status (in detail)/Marital status - Sex".
  - Both tables were downloaded on 28 November 2026.
- Definition, living alone ("alleinlebend"): people who form a one-person private household (the database's household type "Einpersonenhaushalte", which it also calls "Singlehaushalte").
- **Living alone is not the same as being single.** Lone parents live with their children and are therefore not counted as living alone. In Germany as a whole, 631,381 women and 141,477 men aged 30 to 39 live in a household with a lone mother, and 134,509 men and 22,621 women in a household with a lone father; these counts include everyone aged 30 to 39 in such households, including adult children. An adult who lives with both parents is counted in a couple household. A person who lives alone may have a partner who lives elsewhere.
- Definition, never married ("ledig"): the legal marital status from the population registers: people who have never married and never entered a registered partnership. Never-married people who live with an unmarried partner still count as never married.
- Marital status was not stated for 2.0% of men and 1.5% of women aged 30 to 39 in Germany as a whole, and for up to 8.0% of men in some cities (Kaiserslautern 8.0%, Trier 7.7%, Emden 7.5%). They are not in the never-married counts behind the ratio in the last column.
- The marital status table counts all registered residents. The living alone table covers private households only.
- Census 2022 protects confidentiality with the cell key method: some values are changed slightly from their original value. Men and women therefore do not always add up exactly to the totals, and the districts do not add up exactly to Germany.
- The Zensus database notes for table 1000A-3002: "Members of the federal armed forces, the police authorities and the foreign service active abroad as well as their families resident there are only included in the results of the regional unit 'Germany'." In that table the 400 districts add up to 968 fewer men and 598 fewer women aged 30 to 39 than the figure for Germany.
- No district is left out. The smallest counts in any district are 216 women living alone (Suhl), 517 men living alone (Schwabach) and 663 never-married women (Zweibrücken).

### fr-tableau-territoires.csv (France)

Semicolon-separated, UTF-8 with BOM. 100 departments, then 17 regions, then 129 communes with at least 50,000 people in households, then two total rows: "France métropolitaine" and "France hors Mayotte" (France excluding Mayotte). Within each level the rows are sorted by the exact (unrounded) ratio of men to women not in a couple, highest first. Ratios are whole numbers.

| Column | Meaning |
|---|---|
| Niveau | Level: "Département", "Région", "Commune" or "France" |
| Territoire | Name of the area. The two communes called Saint-Denis are told apart by their department in brackets |
| Hommes pour 100 femmes (ne vivant pas en couple) | Men per 100 women among people aged 30 to 39 not in a couple |
| Hommes ne vivant pas en couple, 30 à 39 ans | Men aged 30 to 39 not in a couple, rounded to whole persons |
| Femmes ne vivant pas en couple, 30 à 39 ans | Women aged 30 to 39 not in a couple, rounded to whole persons |
| Hommes pour 100 femmes (ensemble des 30 à 39 ans) | All men per 100 women aged 30 to 39 in households |
| Région | Region of the department (filled in for departments only) |
| Département | Department of the commune (filled in for communes only) |

- Source: INSEE, Recensement de la population 2023 (RP2023), exploitation complémentaire, detailed tables "Ménages en 2023", table MEN7 "Population des ménages selon le mode de cohabitation", data set DS_RP_TD_MENAGES_FST_COMP_2023, https://www.insee.fr/fr/statistiques/9006167?sommaire=9006187. The collection "Couples-Familles-Ménages en 2023" was published on 25 June 2026; the page for these tables shows "Paru le : 13/10/2026". Geography as of 1 January 2026. France excluding Mayotte. RP2023 combines the annual census surveys of 2021 to 2025, with results brought to 1 January 2023. Age groups 30 to 34 and 35 to 39; age is the age at the time of the survey.
- Definition, not in a couple ("ne vivant pas en couple"): everyone aged 30 to 39 in an ordinary household who is not an adult in a couple. This covers children who live with their parents, lone parents, people outside a family in a household of several people, and people who live alone. A couple is two people who live together, married or not.
- Only the household population (population des ménages, people living in an ordinary dwelling) is counted. People in communal establishments (communautés) such as retirement homes, hostels, barracks, boarding schools and prisons are not included.
- In communes with 10,000 or more inhabitants the census is based on a sample of dwellings, and in communes with fewer than 10,000 inhabitants the exploitation complémentaire codes one household in five. All figures are therefore weighted estimates, with decimals in the source. Counts are rounded to whole persons; ratios are calculated once from the unrounded estimates. Small differences between areas should be read with care.
- The four overseas departments (Guadeloupe, Martinique, Guyane, La Réunion) are included. Mayotte is not.
- Paris, Lyon and Marseille are listed as whole communes, not by arrondissement.
- No department in INSEE's table and no commune with at least 50,000 people in households is left out. The smallest group of men or women not in a couple is 884 in a department (Lozère) and 849 in a commune (Cholet).

## Pages with the full tables

Each table is also shown, with notes on the method, in the local language, on a page at sugarfar.com:

- Denmark: https://sugarfar.com/da/blog/enlige-maend-og-kvinder-i-30erne-kommuner
- Ireland: https://sugarfar.com/en-IE/blog/never-married-in-their-thirties-ireland-census
- Netherlands: https://sugarfar.com/nl/blog/dertigers-zonder-partner-per-gemeente
- Czechia: https://sugarfar.com/cs/blog/svobodni-muzi-a-zeny-podle-orp
- England and Wales: https://sugarfar.com/blog/not-living-in-a-couple-in-their-thirties-census-2021
- Germany: https://sugarfar.com/de/blog/alleinlebende-30-bis-39-zensus-2022-kreise
- France: https://sugarfar.com/fr/blog/trentenaires-ne-vivant-pas-en-couple-par-departement

## Licence and required attribution

Our tables and this README are licensed under the Creative Commons Attribution 4.0 International licence (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/. The underlying counts remain under the licences of the statistics offices. If you reuse the files, keep the attribution for each source you use:

- **Denmark:** Statistics Denmark allows free reuse, also commercial, if the source is given, and says this corresponds to CC BY 4.0. Processed figures must be marked as such. Attribution: "Source: Sugarfar's calculations based on figures from Statistics Denmark (Danmarks Statistik), https://statistikbanken.dk/FAM100N". Terms: https://www.dst.dk/da/presse/kildeangivelse
- **Ireland:** CSO statistics are licensed under CC BY 4.0; the Government of Ireland holds the copyright. Attribution: "Source: Central Statistics Office, Ireland, Census of Population 2022, table FY008B, licensed under CC BY 4.0. Ratios and percentages calculated by Sugarfar." Terms: https://www.cso.ie/en/aboutus/whoweare/copyrightpolicy/
- **Netherlands:** CBS content is licensed under CC BY 4.0, and naming CBS as the source is mandatory. Attribution: "Source: Statistics Netherlands (CBS), StatLine table 86411NED, licensed under CC BY 4.0. Counts combined and ratios calculated by Sugarfar." Reuse must not suggest that CBS endorses the derived work. Terms: https://www.cbs.nl/en-gb/about-us/website/copyright
- **Czechia:** CZSO statistical data are licensed under CC BY 4.0. Anyone who disseminates them must state the licence terms, preferably with a link to the conditions page, and adjusted or derived data must be labelled as such. Attribution: "Source: Czech Statistical Office (ČSÚ), Population and Housing Census 2021, DataStat datasets SLDOBM01 and SLDZOB11. The ratios and percentages are derived data calculated by Sugarfar and are not official CZSO statistics." Terms: https://csu.gov.cz/conditions_for_use_and_further_dissemination
- **England and Wales:** ONS data are Crown copyright and licensed under the Open Government Licence v3.0, which is compatible with CC BY 4.0. Attribution: "Contains public sector information licensed under the Open Government Licence v3.0." and, as the ONS asks for adapted content, "Adapted from data from the Office for National Statistics licensed under the Open Government Licence v.3.0." Licence: https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/
- **Germany:** Census 2022 data are licensed under the Data licence Germany - attribution - Version 2.0 (dl-de/by-2-0), which allows commercial use, changes and combination into new data sets, provided the source note names the provider, the licence and the data set, and says that the data were changed. Attribution: "Source: © Statistische Ämter des Bundes und der Länder, Deutschland, 2026, Zensus 2022, tables 1000A-3112 (https://ergebnisse.zensus2022.de/datenbank/online/table/1000A-3112) and 1000A-3002 (https://ergebnisse.zensus2022.de/datenbank/online/table/1000A-3002), licensed under dl-de/by-2-0 (www.govdata.de/dl-de/by-2-0). Data changed: the two tables put into one file, district names shortened, district types added and ratios calculated by Sugarfar." Licence: https://www.govdata.de/dl-de/by-2-0
- **France:** INSEE data are made available under the Licence Ouverte / Open Licence 2.0 (Etalab), which allows free reuse, also commercial, provided the source is given as "Source: Insee", the date of the last update is mentioned and the meaning of the data is not altered. The licence states that it is compatible with any free licence that requires attribution. Attribution: "Source: Insee, RP2023 exploitation complémentaire, table MEN7 (data page dated 13 October 2026; first published 25 June 2026). Counts rounded and ratios calculated by Sugarfar." Terms: https://www.insee.fr/en/information/2409130

To credit this dataset: Sugarfar (2026). Men and women aged 30 to 39 who are single, never married, living alone or not living in a couple, by local area: Denmark, Ireland, the Netherlands, Czechia, England and Wales, Germany and France (version 2.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24626874. All versions: https://doi.org/10.5281/zenodo.24622808

## Checksums (SHA-256)

```
4ab7f2b516fb7085c46637a9fb6f131e286d13ecf5da9a1327ce8bf68853b45b  dk-kommuner.csv
f1737a6edf355233e5a386fa4d70aba2f37f5df73332efbbdb20c67b33b53ce4  ie-county.csv
2e9cd8fc03e063a39e105d5155c8ca30a8a03776e1111f6973c1efb86001a009  nl-gemeenten.csv
fb53124c5092963f11187f7922e099438166e9b6a4e261487d33b28070561673  cz-tabulka-orp.csv
84a333dc03735cf2a14beee539aa3bb4785588f5a68b34b394c5de93d8ffde6a  gb-tabel.csv
b34cf600c9703b84122d6253b386ab7d0af230e5cce2728d7f035a804a6bf52d  de-tabelle-kreise.csv
2b3a504c762c24dc125e741375ce9ba4ca63af01513f7ff7d68804f83e33fba2  fr-tableau-territoires.csv
```

## Contact

Questions and corrections: press@sugarfar.com
