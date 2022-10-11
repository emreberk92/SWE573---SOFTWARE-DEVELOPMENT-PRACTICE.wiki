Welcome to the wiki page of the SWE573/SOFTWARE-DEVELOPMENT-PRACTICE project!

SELECT ?item ?itemLabel WHERE 
{   
    ?item wdt:P21 wd:Q6581072 .
    SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
