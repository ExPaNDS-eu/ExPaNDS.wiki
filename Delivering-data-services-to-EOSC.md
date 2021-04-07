# How is ExPaNDS delivering its data services to PaNOSC and EOSC

Report from our [workshop on EOSC](https://indico.desy.de/event/29297/) is being published here.

Table of contents:  
:construction: 

## OAI-PMH and its implementation for PaN data catalogues
### OAI-PMH
The Open Archives Initiative Protocol for Metadata Harvesting (OAI-PMH) is a low barrier mechanism for repository interoperability.
* __OAI-PMH__: is a set of six verbs or services that are invoked within HTTP
* __Data Providers__: are repositories that expose structured metadata via OAI-PMH. A network accessible server that can process the six OAI-PMH requests. (our facilities which implemented the OAI-PMH)
* __Service Providers__: then make OAI-PMH service requests to harvest that metadata. (DataCite, B2FIND, OpenAIRE…)

It enables to expose the metadata you have in your data catalogue in a standard way, and represents an easy way to integrate in B2FIND and OpenAIRE. It uses a predefined set of urls that can be invoked.

Simplified diagram of what an OAI-PMH is:  
_Credits to Carlo_  
![](https://github.com/ExPaNDS-eu/ExPaNDS/blob/master/WP3/OAI-PMH-simplified-scheme.png)

Definitions:
* __Resource__: data collected during an experiment
* __Item__: all metadata around the data (entry in a collection)
* __Record__: item in the standardised XML format

List of the 6 OAI-PMH verbs and their meaning:
#### GetRecord
`http://<end-point-address>/oai?verb=GetRecord&metadataPrefix=[Metadata_Prefix]&identifier=[Identifier]`  
* Returns the metadata record the `[Identifier]` points to, with the XML returned in the designated `[Metadata_Prefix]`.
* For example: https://doi.psi.ch/oaipmh/oai?verb=GetRecord&metadataPrefix=oai_datacite&identifier=10.16907/f1285417-f190-4563-a8ee-04ebd9246a21

#### Identify
`http://<end-point-address>/oai?verb=Identify`
* Returns basic info about the repository.
* For example: https://doi.psi.ch/oaipmh/oai?verb=Identify

#### ListIdentifiers
`http://<end-point-address>/oai?verb=ListIdentifiers&metadataPrefix=[Metadata_Prefix]`
* Returns a list of all record identifiers with date of last modification.
* For example: https://doi.psi.ch/oaipmh/oai?verb=ListIdentifiers&metadataPrefix=oai_dc

#### ListMetadataFormats
`http://<end-point-address>/oai?verb=ListMetadataFormats`
* Returns a list of all metadata formats available (with the `Metadata_Prefix` used in other queries).
* For example: https://doi.psi.ch/oaipmh/oai?verb=ListMetadataFormats

#### ListRecords
`http://<end-point-address>/oai?verb=ListRecords&metadataPrefix=[Metadata_Prefix]`
* Returns all of the metadata records for the given prefix.
* For example: https://doi.psi.ch/oaipmh/oai?verb=ListRecords&metadataPrefix=oai_dc

#### ListSets
`http://<end-point-address>/oai?verb=ListSets`
* Returns list of available Sets.
* Currently not supported by the SciCat implementation.

The service provider then does a scheduled harvesting of the metadata using these urls.

#### Status of ExPaNDS facilities towards a reachable OAI-PMH endpoint
| Facility | Data catalogue | Status of OAI-PMH endpoint | Link  |
| -        | -              | -                          | -     |
| ALBA     | ICAT           | In progress - next weeks
| DESY     | Custom         | Not planned yet
| Diamond  | ICAT           | In progress - target date? |
| Elettra  |
| HZB      | ICAT           | In progress - target date? |
| HZDR     |
| MAX IV   | SciCat         | In place but no data yet   | 
| PSI      | SciCat         | In place since 03.2021     | https://doi.psi.ch/oaipmh/oai?verb=Identify |
| SOLEIL   |
| ISIS     |

### SciCat implementation
:construction: 

### ICAT implementation 
:construction: 