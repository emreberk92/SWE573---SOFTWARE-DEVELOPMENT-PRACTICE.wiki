Welcome to the wiki page of the SWE573/SOFTWARE-DEVELOPMENT-PRACTICE project!

# **About**

SWE573 SWE Development Practice project, which consists of 3 milestones.

# **The Content of the Project**

The project consists of 3 milestones as followed:
1. Milestone 1
2. Milestone 2
3. Milestone 3

# **Wikidata Practice**

A query, which finds the cities in Germany.

`SELECT DISTINCT ?item ?itemLabel WHERE {
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE]". }
  {
    SELECT DISTINCT ?item WHERE {
      ?item p:P17 ?statement0.
      ?statement0 (ps:P17/(wdt:P279*)) wd:Q183.
    }
    LIMIT 100
  }
}`



