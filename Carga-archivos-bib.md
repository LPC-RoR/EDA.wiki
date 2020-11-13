> Carga de Archivo
```
archivos=Dir.glob("/home/hugo/eda/app/assets/cargas/**/*")
file = File.open(archivos[0])
file_data = file.read
articles = file_data.split('@article')
a=ApplicationController::helpers.articulo_bib(articles[1])
```

> Campos leidos
```
["Author", 
 "Title", 
 "Journal", 
 "Year", 
 "Volume", 
 "Month", 
 "Abstract", 
 "Publisher", 
 "Address", 
 "Type", 
 "Language", 
 "Affiliation", 
 "DOI", 
 "Article-Number", 
 "ISSN", 
 "EISSN", 
 "Keywords", 
 "Keywords-Plus", 
 "Research-Areas", 
 "Web-of-Science-Categories", 
 "Author-Email", 
 "Funding-Acknowledgement", 
 "Funding-Text", 
 "Number-of-Cited-References", 
 "Times-Cited", 
 "Usage-Count-Last-180-days", 
 "Usage-Count-Since-2013", 
 "Journal-ISO", 
 "Doc-Delivery-Number", 
 "Unique-ID", 
 "DA"]
```
> Autómata

![Automata](https://github.com/LPC-RoR/EDA/blob/main/bib.jpeg)