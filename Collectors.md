# List of all collectors
These are available at https://github.com/DECODEproject/bcnnow/tree/master/apps/backend/data

## AsiaCollector
It is the system in charge of city equipment. This system fulfills two functions. One is to keep an up to date record of all city buildings and their usage, while the second is to keep a day to day agenda of all public activities held on public buildings. _FILE. XML._

## BicingCollector
It is the Bicing stations (bike transport) system of the city of Barcelona. This data source includes elements relating to address (street and number), nearest stations, station status, number of parking spaces and also the number of bikes, mechanics and electrics, available._API. JSON._

## CityOsCollector
Internal data lake of the city council, currently under final stages of development, scheduled to start working by January 2018. Currently, initial use cases are being considered for the platform, but eventually the data from ODI, Sentilo, IRIS, ASIA and many other city council sources will be connected to the infrastructure. _ACCESS NOT AVAILABLE (via OAuth 2.0). Web Feature Service (WFS)._

## DecidimCollector
Proposals and meetings from [PAM process at Decidim Barcelona](https://www.decidim.barcelona/processes/pam/) through the [GraphQL API](https://www.decidim.barcelona/api/docs). _API. JSON._

## DecodeCollector

## EquipmentCollector

## InsideAirbnbCollector
It is an independent, non-commercial set of tools and data that allows users to explore how Airbnb is being used in cities. It is a mission-driven activist project which provides data and tools for an informed debate on the impact of Airbnb on residential communities, also for Barcelona. _FILE. CSV._

## IrisCollector
It is the “citizen relation system” of the city. An infrastructure that handles all the citizen interactions with the city via phone, person, email or other online means. It stores citizens demands and requirements, which are classified according to a predefined ontology and sent to its allocated supervisors. The city council has then roughly 30 days to attend to those petitions, some of which are tagged with geolocated information. _FILE. JSON _

## OHBCollector(OHB Indicators 1, 2 and 3)
The Barcelona City Council, the Metropolitan Area of Barcelona (AMB), the Barcelona Provincial Council and the Generalitat/Catalan Government created, in July 2017, a supra-municipal instrument for the analysis and consultation of data related to housing. The institution, named the Barcelona Housing Observatory (O-HB) (Observatori Metropolità de l'Habitatge de Barcelona (O-HB)), is presented as the reference body for citizens and administrations in housing matters, a service to review and analyze the available data on this matter. 
The O-HB provides citizens with a home data viewer (available at http://www.ohb.cat/ ) with associated cartography and an interactive report where all the indicators can be consulted. The O-HB interactive platform includes 63 indicators, grouped together using the following themes:

* Housing stock.
* Construction and renovation.
* Socio-demographic and socio-economic factors.
* Housing market.
* Housing continuity, access and maintenance issues.
* Housing policies.
* Territory.

However, we deem it appropriate to integrate and explore three of these indicators with other external and public sources available in BarcelonaNow, namely the INSIDE AIRBNB data.

* OHB1 - Housing for tourist use (apartments, housing used for tourism (HUTs) and rural tourism) for every 1,000 inhabitants.
* OHB2 - Average contract rental income per m2 (€ m2 / month).
* OHB3 - Offer of rooms in hotels and pensions for 1,000 inhabitants.

## PointsInterestCollector

## SentiloCollector: 
IoT sensor platform of the city. Currently a closed platform, accessible only to partners, which also has a public area. The platform allows to connect and consume sensors in a federated way. It contains mainly sensors from city council services and pilot projects that have been connected as proof. _API. JSON._

## SmartCitizenCollector
It is a platform to generate participatory processes of people in the cities. Connecting data, people and knowledge, the objective of the platform is to build productive open indicators and distributed tools._ API. JSON. _

## TouristicHouse

It is the “Tourist housing” of the city. Historical resources which contain data available until the last week of the term are published. The resources are ordered by year and term, information that can be found in the name of the resource._ API. CSV. _

# Getting started with adding new collector

_This guide is based on the experience of [DecidimCollector](https://github.com/DECODEproject/bcnnow/tree/dddc/apps/backend/data/collectors/pull/DecidimCollector)._ 

The collectors folder is organized in a way that the collectors which use pull technology and the collectors which use push technology are subdivided in two different folders. 

Each collector has its folder with three files: a configuration file, a payload definition file, and an execution file. The first one includes a Python class that defines a JSON record with all the configuration parameters needed by the collector. The second one contains a Python class with all the record attributes which are specific of that kind of data source, getter and setter methods, and a method which returns a JSON record containing all the attributes. The third one contains a Python class with four methods: _start()_ is the main method whose purpose is to loop for all the files to be accessed or all the API calls to be executed. For each file or API access, it calls the _sendRequest()_ which takes a URL as parameter and returns the data retrieved from that URL. According to the access method, _sendRequest()_ is able to get data with different formats (e.g. API, XML, CSV, JSON) by using the proper Python package. Once the data is retrieved, _start()_ calls _saveData(_). This method has the purpose of accessing each record represented in the original format, calling _buildRecord()_ to create an instance of the record coded in the internal unified format for that data source and using _store()_ from StorageHelper to save the record into MongoDB. Sending records to Kafka is also possible just by updating the corresponding JSON attribute of the main configuration file of the project (i.e., bcnnow-master/config/Config.py). 

The execution file of each collector should be inserted into the cron job whenever a collector requires to be periodically executed to get data from the original source (this is not the case for _DecidimCollector_).

In particular, the following files were added to the _DecidimCollector_ folder:
- Config.py
- DecidimProposalCollector.py
- DecidimProposalPayload.py
- DecidimMeetingCollector.py
- DecidimMeetingPayload.py

Then, to allow citizens to explore the data, the dataset must be added to the [list of datasets](https://github.com/DECODEproject/bcnnow/blob/dddc/apps/frontend/js/dashboard/datasets.js). 

If it were of interest, the panel to be shown when a map marker is clicked can be customized at the _getMakerPanel()_ method [of the main JS](https://github.com/DECODEproject/bcnnow/blob/master/apps/frontend/js/dashboard/main.js).

To create a permanent dashboard in BarcelonaNow, the corresponding page should be added at the [main HTML](https://github.com/DECODEproject/bcnnow/blob/master/apps/frontend/main.html) and the [dashboard JS](https://github.com/DECODEproject/bcnnow/blob/master/apps/frontend/js/dashboard/dashboard.js).

The code of the full process can be examined at [this pull request](https://github.com/DECODEproject/bcnnow/pull/33/files)