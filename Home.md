## Arquitectura

* Partimos de enfermedades semilla (ES, CAT) 
* Cada término semilla genera una bolsa de palabras desde dos recursos:
  * Embeddings (términos próximos) de Wikipedia + Wikipedia Médica
  * Embeddings del propio Twitter que se va generando
* Twitter extractor: una colección por enfermedad
  * Logstash
  * Filtrado
  * Elastic Search
  * Dashboard de Kibana

