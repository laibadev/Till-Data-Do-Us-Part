## Search Information

- Date: 20 December 2026
- Tool: ckan-mcp-server
- AI Assistant: GitHub Copilot
- Environment: Visual Studio Code
- Data Portal: https://dati.comune.milano.it/
- MCP Server: https://ckan-mcp-server.andy-pr.workers.dev/mcp

## Objective

The objective of this exercise was to explore and verify
the availability of open datasets suitable for investigating
the historical, cultural and demographic evolution of
marriage patterns in Milan.

## Original Search 
User: helo

Copilot: Hello! How can I help you today?

User: explore the Municipality of Milan's Open Data Portal ([https://dati.comune.milano.it/](https://dati.comune.milano.it/)) and identify datasets suitable for investigating how marriage patterns in Milan have evolved over time, including historical trends, ceremony types, spouses' citizenship, age distributions and residents' marital status.

Copilot: Search Tools

Check CKAN Server Status
Completed with input: {
  "server_url": "https://dati.comune.milano.it"
}

Search CKAN Datasets
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "matrimoni",
  "rows": 20,
  "response_format": "json"
}

Search CKAN Datasets
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "matrimonio",
  "rows": 20,
  "response_format": "json"
}

Search CKAN Datasets
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "stato civile",
  "rows": 20,
  "response_format": "json"
}

Search CKAN Datasets
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "cittadinanza",
  "rows": 20,
  "response_format": "json"
}

Analyze CKAN Datasets and DataStore Schema
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "ds1496-popolazione-censimenti-storici-matrimoni-dal-1948",
  "rows": 2,
  "response_format": "json"
}

Analyze CKAN Datasets and DataStore Schema
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "ds138-popolazione-matrimoni-celebrati",
  "rows": 3,
  "response_format": "json"
}

Analyze CKAN Datasets and DataStore Schema
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "ds1947-popolazione-matrimoni-celebrati-a-milano-per-rito-e-cittadinanza",
  "rows": 2,
  "response_format": "json"
}

Analyze CKAN Datasets and DataStore Schema
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "ds1950-popolazione-matrimoni-celebrati-a-milano-per-classi-di-eta",
  "rows": 2,
  "response_format": "json"
}

Analyze CKAN Datasets and DataStore Schema
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "ds301_popolazione-censimenti-storici-popolazione-per-stato-civile-1886-2011",
  "rows": 2,
  "response_format": "json"
}

Search Tools

Search CKAN Datasets
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "matrimoni residente Milano",
  "rows": 15,
  "response_format": "json"
}

Search CKAN Datasets
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "matrimoni classi età",
  "rows": 15,
  "response_format": "json"
}

Search CKAN Datasets
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "popolazione residente stato civile",
  "rows": 15,
  "response_format": "json"
}

Search CKAN DataStore
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "resource_id": "c3af91f8-5739-41db-8742-fb920bd7a2ba",
  "limit": 5,
  "response_format": "json"
}

Search CKAN DataStore
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "resource_id": "600800f6-392c-4626-86f3-a92733aae4d0",
  "limit": 5,
  "response_format": "json"
}

Search CKAN DataStore
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "resource_id": "441469ab-8b91-4fbd-8fd4-394973e642a5",
  "limit": 5,
  "response_format": "json"
}

Analyze CKAN Datasets and DataStore Schema
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "ds223-popolazione-residenti-stato-civile-eta-cittadinanza",
  "rows": 1,
  "response_format": "json"
}

Analyze CKAN Datasets and DataStore Schema
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "ds132-popolazione-matrimoni-coniuge-residente",
  "rows": 1,
  "response_format": "json"
}

Analyze CKAN Datasets and DataStore Schema
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "ds1949-popolazione-matrimoni-con-almeno-un-coniuge-residente-a-milano-per-rito-e-cittadinanza",
  "rows": 1,
  "response_format": "json"
}

Analyze CKAN Datasets and DataStore Schema
Completed with input: {
  "server_url": "https://dati.comune.milano.it",
  "q": "ds1952-popolazione-matrimoni-con-almeno-un-coniuge-residente-a-milano-suddivisi-per-classi-di-eta",
  "rows": 1,
  "response_format": "json"
}

I found a strong set of datasets on Milan’s Open Data Portal. The main caveat is that the marriage variables are split across datasets, especially from 2021 onward.

### Marriage trends and ceremony types
- [Numero di matrimoni – serie storica dal 1948](https://dati.comune.milano.it/dataset/ds1496-popolazione-censimenti-storici-matrimoni-dal-1948): Annual counts of civil and religious marriages, covering **1948–2024**. Best starting point for the long-run trend and changes in ceremony type.
- [Matrimoni celebrati a Milano](https://dati.comune.milano.it/dataset/ds138-popolazione-matrimoni-celebrati): Covers **2003–2020**, with annual counts by rite and spouses’ citizenship.
- [Matrimoni celebrati a Milano per rito e cittadinanza](https://dati.comune.milano.it/dataset/ds1947-popolazione-matrimoni-celebrati-a-milano-per-rito-e-cittadinanza): Covers **2021–2024**; breaks marriages down by rite and each spouse’s citizenship. The data distinguishes Italian and foreign citizenship.

### Spouses’ ages
- [Matrimoni celebrati per classi di età](https://dati.comune.milano.it/dataset/ds1950-popolazione-matrimoni-celebrati-a-milano-per-classi-di-eta): **2021–2024**, with age classes for each spouse.
- For marriages involving at least one Milan resident, there are matching **2021–2024** datasets: [by rite and citizenship](https://dati.comune.milano.it/dataset/ds1949-popolazione-matrimoni-con-almeno-un-coniuge-residente-a-milano-per-rito-e-cittadinanza) and [by age class](https://dati.comune.milano.it/dataset/ds1952-popolazione-matrimoni-con-almeno-un-coniuge-residente-a-milano-suddivisi-per-classi-di-eta).

### Marriages involving residents
- [Matrimoni con almeno un coniuge residente a Milano](https://dati.comune.milano.it/dataset/ds132-popolazione-matrimoni-coniuge-residente): Covers **2011–2020**, with counts by year, rite and spouses’ citizenship. Use this—and the 2021–2024 resident-specific datasets above—when the question is about residents’ marriages rather than all ceremonies held in Milan.

### Residents’ marital status
- [Censimenti storici: popolazione per stato civile](https://dati.comune.milano.it/dataset/ds301_popolazione-censimenti-storici-popolazione-per-stato-civile-1886-2011): Census population by marital status and gender. The notes describe coverage from **1861 to 2011**, with no censuses in 1891 and 1941; they also warn that early figures and city boundaries differ. The title says “1886–2011,” so verify the first year against the data before using it.
- [Residenti per stato civile, genere, età e cittadinanza](https://dati.comune.milano.it/dataset/ds223-popolazione-residenti-stato-civile-eta-cittadinanza): **2012–2025**, with estimated counts by age, gender and citizenship. The city says estimates are needed because marital-status information is missing for some residents. This can extend the census series, but it is a methodological break.

**Research tip:** Treat “marriages celebrated in Milan” and “marriages involving at least one Milan resident” as different populations. Also, although the descriptions for the 2003–2020 marriage datasets mention age and premarital status, the queryable CSV schemas I checked expose only year, rite, spouses’ citizenship and count. For age comparisons, the clearly structured series I found is **2021–2024**.

## Dataset Selection and Justification

Nine candidate datasets were identified in the final
search response. Five were selected for the project.

| Dataset | Selected | Justification |
|---------|----------|---------------|
| DS1496 | Yes | Historical marriage trends and ceremony types |
| DS138 | Yes | Ceremony and citizenship analysis for 2003–2020 |
| DS1947 | Yes | Extends ceremony and citizenship analysis to 2024 |
| DS1950 | Yes | Analysis of spouses' age distributions and pairings |
| DS223 | Yes | Analysis of residents' marital status |
| DS1949 | No | Different population coverage |
| DS1952 | No | Different population coverage |
| DS132 | No | Includes marriages involving at least one Milan resident |
| DS301 | No | Historical census data with methodological differences |

## Selection Criteria

- Relevance to the research questions
- Geographical coverage of Milan
- Appropriate temporal coverage
- Availability in machine-readable CSV format
- Explicit open license permitting reuse
- Compatibility with other selected datasets


## Conclusion

The MCP-assisted search confirmed the relevance of the
five selected datasets and identified alternative sources.
Examining their schemas helped establish the feasibility
of the research questions and identify limitations that
must be considered during data cleaning and analysis.