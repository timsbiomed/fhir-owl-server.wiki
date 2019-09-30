## In-memory OWL service provider

As a proof of concept, we first implemented an in-memory OWL service provider and tested it with the [STATO ontology](http://stato-ontology.org/). The goal is to find a quick way to verify that it's possible to build CodeSystem from an OWL ontology, with minimal consideration of the performance of loading the OWL ontology. This quick and dirty approach allowed us to implement an FHIR terminology service with minimal functionalities and proved that it's feasible to create a wrapper-based FHIR terminology service using the HAPI-FHIR API library. 

The STATO ontology is relatively small (888 terms in version RC1.4). However, while loading the ontology from a PURL (http://purl.obolibrary.org/obo/stato.owl) takes less than 2s, the transformation of the OWLOntology object to CodeSystem with OWLAPI takes more than 20s. (Tested on a 32G RAM, 16-core Mac Notebook Pro). 



