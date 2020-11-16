### Carga de Archivos `.bib`

Implementamos el proceso de archivos `.bib`, específicamente los entregados por el repositorio _Web Of Science_.

> Carga de Archivo
```
archivos=Dir.glob("/home/hugo/eda/app/assets/cargas/**/*")
file = File.open(archivos[0])
file_data = file.read
articles = file_data.split('@article')
a=ApplicationController::helpers.articulo_bib(articles[1])
```

> Campos captura

<table>
<thead>
 <tr><th>Campo</th><th>nombre</th><th>carga</th><th>proceso</th></tr>
</thead>
<tbody>
 <tr><td>"Author"</td><td>author</td><td>si</td><td>si</td></tr>
 <tr><td>"Title"</td><td>title</td><td>si</td><td>no</td></tr>
 <tr><td>"Journal"</td><td>journal</td><td>si</td><td>no</td></tr>
 <tr><td>"Year"</td><td>year</td><td>si</td><td>no</td></tr>
 <tr><td>"Volume"</td><td>volume</td><td>si</td><td>no</td></tr>
 <tr><td>"Month"</td><td>month</td><td>si</td><td>no</td></tr>
 <tr><td>"Abstract"</td><td>abstract</td><td>si</td><td>no</td></tr>
 <tr><td>"Publisher"</td><td>publisher</td><td>si</td><td>no</td></tr>
 <tr><td>"Address"</td><td>address</td><td>configurable</td><td>no</td></tr>
 <tr><td>"Type"</td><td>type</td><td>configurable</td><td>no</td></tr>
 <tr><td>"Language"</td><td>language</td><td>si</td><td>no</td></tr>
 <tr><td>"Affiliation"</td><td>affiliation</td><td>si</td><td>no</td></tr>
 <tr><td>"DOI"</td><td>doi</td><td>si</td><td>no</td></tr>
 <tr><td>"Article-Number"</td><td>article_number</td><td>configurable</td><td>no</td></tr>
 <tr><td>"ISSN"</td><td>issn</td><td>configurable</td><td>no</td>g</tr>
 <tr><td>"EISSN"</td><td>eissn</td><td>configurable</td><td>no</td></tr>
 <tr><td>"Keywords"</td><td>keywords</td><td>si</td><td>si</td></tr>
 <tr><td>"Keywords-Plus"</td><td>keywords_plus</td><td>si</td><td>si</td></tr>
 <tr><td>"Research-Areas"</td><td>research_areas</td><td>si</td><td>si</td></tr>
 <tr><td>"Web-of-Science-Categories"</td><td>web_of_science_categories</td><td>si</td><td>si</td></tr>
 <tr><td>"Author-Email"</td><td>author_email</td><td>configurable</td><td>no</td></tr>
 <tr><td>"Funding-Acknowledgement"</td><td>funding_acknowledgement</td><td>no</td><td>no</td></tr>
 <tr><td>"Funding-Text"</td><td>funding_text</td><td>no</td><td>no</td></tr>
 <tr><td>"Number-of-Cited-References"</td><td>number_of_cited_references</td><td>no</td><td>no</td></tr>
 <tr><td>"Times-Cited"</td><td>times_cited</td><td>no</td><td>no</td></tr>
 <tr><td>"Usage-Count-Last-180-days"</td><td>usage_count_last-180-days</td><td>no</td><td>no</td></tr>
 <tr><td>"Usage-Count-Since-2013"</td><td>usage_count_since_2013</td><td>no</td><td>no</td></tr>
 <tr><td>"Journal-ISO"</td><td>journal_iso</td><td>no</td><td>no</td></tr>
 <tr><td>"Doc-Delivery-Number"</td><td>doc_delivery_number</td><td>no</td><td>no</td></tr>
 <tr><td>"Unique-ID"</td><td>unique_id</td><td>si</td><td>no</td></tr>
 <tr><td>"DA"</td><td>da</td><td>configurable</td><td>no</td></tr>
</tbody>
</table>

> Scaffold
```
$ rails g migration addBidToPublicacion author title:index journal year volume month abstract:text publisher address type language affiliation doi:index article_number issn eissn keywords keywords_plus research_areas web_of_science_categories author_email unique_id:index da
```

> Autómata

![Automata](https://github.com/LPC-RoR/EDA/blob/main/bib.jpeg)