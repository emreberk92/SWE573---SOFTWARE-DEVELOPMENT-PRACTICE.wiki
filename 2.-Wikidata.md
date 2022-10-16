# What is Wikidata?
Wikidata is a free, multilingual and open data source that can be read and edited by anyone and even with machines, and hosted by [Wikimedia Foundation](https://www.wikimedia.org/).

Wikidata can be considered as a central storage for the structured data received from other sister platforms such as [Wikipedia](https://www.wikipedia.org/), [Wikivoyage](https://www.wikivoyage.org/), [Wiktionary](https://www.wiktionary.org/), [Wikisource](https://wikisource.org/wiki/Main_Page), etc.

It also allows user to acquire information by giving inputs using [Wikidata Query Service](https://query.wikidata.org/), where user can create a script for the information searched or use the default filtering options. Below example demonstrates the script, which shows the capital city in Switzerland:

`SELECT DISTINCT ?item ?itemLabel WHERE {`
  `SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]". }`
  `{`
    `SELECT DISTINCT ?item WHERE {`
      `?item p:P1376 ?statement0.`
      `?statement0 (ps:P1376/(wdt:P279*)) wd:Q39.`
    `}`
    `LIMIT 1`
  `}`
`}`