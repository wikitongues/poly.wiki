# Desired behavior

The ideal state of search within the Poly app allows users to conduct searches within two distinct contexts; `local`, and `global`

## Contexts
### Local
From within a book, a search is constrained to the phrases within it. 

### Global
From everywhere outside an individual book, a user should be able to conduct a search on all of the data within Poly. 

For example, running a search from the dashboard, all of the documents and phrases on the store would be searched through for the corresponding result.

## Modular search
Poly should support complex search, with integrated filtering for available properties (such as source or target language presently).

For example, the user should be able to search for a specific phrase in a specific language. "How do I say 'welcome' in Japanese?" would search for all `? - japanese` phrasebooks that have the string 'welcome'.

Refer to the [Data Structures](https://github.com/wikitongues/poly/wiki/Data-Structures) wiki for more information about language names 

## Example queries
* Find all books in german `(had german in source or target language)`
* Find all books between english and spanish `(has english and spanish as source and target languages in either direction)`
* Find all books from english to spanish `(source is english, target is spanish)`
* Find all books by author
* Find all books by date
* How do you say 'welcome' in japanese `(book has japanese, phrase has 'welcome')`

## Poly schema
From [Schema](https://github.com/wikitongues/poly/blob/master/db/schema.rb)
https://github.com/wikitongues/poly/blob/9ad44f40928e41795b92254f62668b6787094ff7/db/schema.rb#L1-L71