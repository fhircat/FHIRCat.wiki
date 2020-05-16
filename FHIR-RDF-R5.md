
```rdf
<http://hl7.org/fhir/Observation/a1fd65c1-a001-45d4-a08b-e6d29d726ba2>
        a                               fhir:Observation ;
        fhir:Observation.code           <http://loinc.org/2708-6> , <http://loinc.org/59408-5> ;
        fhir:Observation.status         "final" ;
        fhir:Observation.subject        <http://hl7.org/fhir/Patient/a770f579-5745-4402-be2a-69c321d0f444> ;
        fhir:Observation.valueQuantity  [ fhir:Quantity.code    "%" ;
                                          fhir:Quantity.system  "http://unitsofmeasure.org" ;
                                          fhir:Quantity.unit    "%" ;
                                          fhir:Quantity.value   "76.73"^^xsd:float
                                        ] ;

        fhir:Resource.id                <http://hl7.org/fhir/Observation/a1fd65c1-a001-45d4-a08b-e6d29d726ba2> .

<http://hl7.org/fhir/Observation/01558311-445e-4240-b7bb-446d02e9dbc7>
        a                               fhir:Observation ;
        fhir:Observation.code           <http://loinc.org/92142-9> ;
        fhir:Observation.status         "final" ;
        fhir:Observation.subject        <http://hl7.org/fhir/Patient/a770f579-5745-4402-be2a-69c321d0f444> ;
        fhir:Observation.valueCodeableConcept
                <http://snomed.info/sct/260385009> ;
        fhir:Observation.valueQuantity  []  ;
        fhir:Resource.id                <http://hl7.org/fhir/Observation/01558311-445e-4240-b7bb-446d02e9dbc7> .

<http://loinc.org/2708-6>
        rdfs:label  "Oxygen saturation in Arterial blood" .

<http://loinc.org/92142-9>
        rdfs:label  "Influenza virus A RNA [Presence] in Respiratory specimen by NAA with probe detection" .

<http://snomed.info/sct/260385009>
        rdfs:label  "Negative (qualifier value)" .

```