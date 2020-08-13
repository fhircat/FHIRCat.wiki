Welcome to the FHIRCat wiki

# Instructions
## How to build contexts for FHIR R4 and latest R5
Starts with org.hl7.fhir.core and produces jsonld_context_files

## How to install contexts on the https://fhircat.org/ server

Clone (or pull) from github repo: https://github.com/fhircat/jsonld_context_files

#### Original 

copy the contents to `/var/www/html/fhir-r4/original/contexts` and `/var/www/html/fhir-r5/original/contexts`

* https://fhircat.org/fhir-r4/original/....context.jsonld  --> Current RDF generator for FHIR R4 content
* https://fhircat.org/fhir-r5/original/....context.jsonld  --> Current RDF generator for FHIR R5 content

#### Proposed

To be done. 

* https://fhircat.org/fhir-r4/proposed/....context.jsonld  --> New RDF Proposal for FHIR R4 content  (Future)
* https://fhircat.org/fhir-r5/proposed/....context.jsonld  --> New RDF Proposal for FHIR R5 content  (Future)

## Directories on AMIAPaper
* data/fhir-r4/examples.json.zip
* data/fhir-r4/examples.ttl.zip

(same for fhir-r5)