#Desired behavior

The ideal state of search within the Poly app allows users to conduct searches within two distinct contexts; `local`, and `global`

##Contexts
###Local
From within a book, a search is constrained to the phrases within it. 

###Global
From everywhere outside an individual book, a user should be able to conduct a search on all of the data within Poly. 

For example, running a search from the dashboard, all of the documents and phrases on the store would be searched through for the corresponding result.

##Modular search
Poly should support complex search, with integrated filtering for available properties (such as source or target language presently).

For example, the user should be able to search for a specific phrase in a specific language. "How do I say 'welcome' in Japanese?" would search for all `? - japanese` phrasebooks that have the string 'welcome'.

Refer to the [Data Structures](https://github.com/wikitongues/poly/wiki/Data-Structures) wiki for more information about language names 

# Elasticsearch

## Benefits

## Cost Analysis

| Provider                     | Free Tier | RAM    | Disk   | # documents | # daily requests | expiration |
| ---                          | ---       | ---    | ---    | ---         | ---              | ---        |
| Bonsai                       | Yes       | 125 MB | 125 MB | 10K         | 10 K             | ?          |
| Amazon Elasticsearch Service | Yes       | 1 GB   | 10 GB  | N/A         | N/A              | 12 months / $18 per month after |
| Elastic Cloud | No ($67 per month) | 1 GB | 16 GB | N/A | N/A | N/A |