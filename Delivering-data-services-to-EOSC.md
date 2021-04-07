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
![](https://github.com/ExPaNDS-eu/ExPaNDS/blob/master/WP3/OAI-PMH-scicat-implementation-scheme.png)
_Credits to Carlo_  
#### From the SciCat _datacalogue_ to SciCat OAI-PMH exposure 
Explaining the diagram above:
1. Using _catanie_ the user decides what publication to publish.
> Note: Having the SciCat front-end (_catanie_) is not required, _catamel_ endpoints can be called in any other way.  
2. The `/PublishedData/{id}/register` endpoint of _catamel_ is called, which draws the aforementioned publication by ID from the _datacalogue_ MongoDB.
3. The `/Scicat/oai/Publication` endpoint of the SciCat OAI-PMH is called, which copies the publication of (2) to the SciCat OAI-PMH mongoDB.
> Note: The SciCat OAI-PMH MongoDB can be the same as the _datacalogue_ MongoDB, this is an implementation choice.  
4. Depending on the need, one of the endpoints `/Scicat/oai?verb=OAI-PMH_verb`, `/openaire/oai?verb=OAI-PMH_verb`, `/panosc/oai?verb=OAI-PMH_verb` is invoked. Each of them draws the publication(s) of interest from the SciCat OAI-PMH mongoDB and formats it (them) in the corresponding XML format.
> Note: The XML formatting depends on the route you set. Currently three different formats are implemented:
> * OpenAIRE compatible - `/openaire/` route - (datacite XML format) 
> * B2FIND compatible - `/Scicat/` route - (dc XML format) and 
> * panosc - `/panosc/` route - (don’t know of any use).  
> 
> In case a new formatting will be required, e.g. DCAT, the SciCat OAI-PMH architecture requires to define a new XML mapper class to be added to the existing mappers and to expose it defining a new route. The XML formatting is thus quite flexible and scalable.  
5. Such XML formatted publications can be consumed by B2FIND, OpenAIRE, etc. via their scheduled harvesting functionality.

#### Step by step deployment of the SciCat OAI-PMH:
1. Clone the [SciCat OAI-PMH repository](https://github.com/SciCatProject/oai-provider-service).
2. Customise the mongo connection parameters [here](https://github.com/SciCatProject/oai-provider-service/tree/master/production) to point to the mongoDB instance to use.
3. Add the key value pair: `oaiProviderRoute: '$url:$port/Scicat/oai/Publication'` to the [`module.exports` map in the `config.local.js` file](https://github.com/SciCatProject/catamel/blob/develop/server/config.local.js-sample#L3-L44) of your catamel service deployment, using the url and port from (2).
4. Run `npm install+node` or build the [Dockerfile](https://github.com/SciCatProject/oai-provider-service/blob/master/Dockerfile) image and run it.
5. Restart the catamel service.

### ICAT implementation 
:construction: 