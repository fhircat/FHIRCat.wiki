

## Observation Example

```ttl

@base <> .
@prefix fhir: <http://hl7.org/fhir/> .

<http://hl7.org/fhir/Observation/f001> a fhir:Observation;
  fhir:Observation.issued "2013-04-03T15:30:10+01:00"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
  fhir:Observation.status "final";
  fhir:Resource.id "f001" .

<<<http://hl7.org/fhir/Observation/f001> fhir:Observation.identifier "6323">> 
  fhir:Identifier.system
    "http://www.bmc.nl/zorgportal/identifiers/observations";
  fhir:Identifier.use "official" .

<<<http://hl7.org/fhir/Observation/f001> fhir:Observation.code <http://loinc.org/15074-8>>>
  fhir:Coding.code "15074-8";
  fhir:Coding.display "Glucose [Moles/volume] in Blood";
  fhir:Coding.system "http://loinc.org" .

<<<http://hl7.org/fhir/Observation/f001> fhir:Observation.subject <http://hl7.org/fhir/Patient/f001>>>
  fhir:Reference.display "P. van de Heuvel";
  fhir:Reference.reference "Patient/f001" .

<<<http://hl7.org/fhir/Observation/f001> fhir:Observation.effectivePeriod.start "2013-04-02T09:30:10+01:00"^^<http://www.w3.org/2001/XMLSchema#dateTime>>>
  fhir:Period.start "2013-04-02T09:30:10+01:00"^^<http://www.w3.org/2001/XMLSchema#dateTime> .

<<<http://hl7.org/fhir/Observation/f001> fhir:Observation.performer <http://hl7.org/fhir/Practitioner/f005>>>
  fhir:Reference.display "A. Langeveld";
  fhir:Reference.reference "Practitioner/f005" .

<<<http://hl7.org/fhir/Observation/f001> fhir:Observation.valueQuantity "6.3 mmol/l">>
  fhir:Quantity.code "mmol/l";
  fhir:Quantity.system "http://unitsofmeasure.org";
  fhir:Quantity.unit "mmol/l";
  fhir:Quantity.value 6.3 .

<<<http://hl7.org/fhir/Observation/f001> fhir:Observation.interpretation <http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation/H>>>
  fhir:Coding.code "H";
  fhir:Coding.display "High";
  fhir:Coding.system "<http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation" .

<<<http://hl7.org/fhir/Observation/f001> fhir:Observation.referenceRange.low "3.1 mmol/l">>
  fhir:Quantity.code "mmol/l";
  fhir:Quantity.system "http://unitsofmeasure.org";
  fhir:Quantity.unit "mmol/l";
  fhir:Quantity.value 3.1 .

<<<http://hl7.org/fhir/Observation/f001> fhir:Observation.referenceRange.high "6.2 mmol/l">>
  fhir:Quantity.code "mmol/l";
  fhir:Quantity.system "http://unitsofmeasure.org";
  fhir:Quantity.unit "mmol/l";
  fhir:Quantity.value 6.2 .

```

## SPARQL*

```sparql

PREFIX fhir: <http://hl7.org/fhir/>

sSELECT * WHERE {

<<?s fhir:Observation.code ?o>> fhir:Coding.display ?display .

} LIMIT 10

```

```sparql
PREFIX fhir: <http://hl7.org/fhir/>

SELECT * WHERE {

 BIND  (<<?s fhir:Observation.code ?o>> AS ?ms)
 ?ms fhir:Coding.display ?display .

} LIMIT 10


```