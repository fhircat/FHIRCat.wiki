

## Data Elements having object class defined in BRIDG model

```sparql

PREFIX isomdr: <http://www.iso.org/11179/MDR#>
PREFIX cmdr: <http://cbiit.nci.nih.gov/caDSR#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ncit: <http://ncicb.nci.nih.gov/xml/owl/EVS/Thesaurus.owl#>
select distinct ?label (count(?label) as ?count) where { 

    ?DE isomdr:Object_Class ?object_class .
    ?object_class cmdr:main_concept ?concept .
    ?concept ncit:A8 ncit:C159501 .
    ?concept ncit:P106 ?semantic_type .
    ?concept rdfs:label ?label .
 

} group by ?label order by DESC(?count)




```