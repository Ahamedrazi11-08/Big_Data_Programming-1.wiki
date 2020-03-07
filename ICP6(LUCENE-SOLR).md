# INTRODUCTION:
## Apache Lucene is a free and open-source search engine software library, originally written completely in Java by Doug Cutting. It is supported by the Apache Software Foundation and is released under the Apache Software License.
## Solr is an open-source enterprise-search platform, written in Java, from the Apache Lucene project. Its major features include full-text search, hit highlighting, faceted search, real-time indexing, dynamic clustering, database integration, NoSQL features and rich document handling.

# Insatance generation ,creation,collection creation,schema editing for films and books using following commands : 
## solrctl instancedir --generate /tmp/films solrctl instancedir --create films /tmp/films solrctl collection --create films
## gedit /tmp/films/conf/schema.xml
## commands:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/films%20creations%20and%20all.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/books-all-commands.PNG)
# schema without editing:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/films%20schema.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/books.schema.PNG)
# schema edited: 
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/films-scema-edited.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/books-schema-edited.PNG)
# films and books document loaded:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/films-loaded.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/books-loaded.PNG)
# 10 Queries:
## films term single query;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/film-1-single%20query.PNG)
## films multi term query:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/film-2-multi-term-query.PNG)
## films wildcard:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/films-3-wildcardquery.PNG)
## films exact match query;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/films-4-exact-match.PNG)
## films fuzzy search query:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/films-5-fuzzy.PNG)
## books exact match query:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/books-1-exactmatch.PNG)
## books multi term query:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/books-2-multi%20term%20query.PNG)
## books range query:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/books-3-range%20query.PNG)
## books sorting;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/books-4-sorting.PNG)
## ## books proximity search:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP6/Documentation/books-5-proximity-search.PNG)
                                                         # THANKS 
