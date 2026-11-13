# Welcome to the One_Earth wiki
This repository contains OWL ontologies and knowledge graphs with models from [One Earth](https://www.oneearth.org/). We have created an OWL model based on their model and have added longitude and langitude coordinates and the appropriate formats for geoSPARQL to reason over arbitrary polygons defined by coordinates. We've also integrated some example data from the site [What3Words](https://what3words.com/). 

## OneEarth Models
The OneEarth models define concepts such as bioregions, realms, and biomes.

In addition they define solutions to climate change. Their solutions are divided up into 3 pillars:
1. Energy Transition. These include making all technologies more energy efficient and bringing to market renewable sources of energy. The energy transition goal is to provide 100% renewable energy access for all. 
2. Nature Conservation. Preserving rain forrests and other bioregions that naturally take carbon out of the atmosphere. The goal for nature conservation is to protect, restore, and connect 50% of lands and seas.
3. Regenerative Agriculture. The goal is to shift to Net-Zero food and fiber systems.

## Gruff Examples
[This file has some examples of visualizations of SPARQL queries in Gruff](https://github.com/mdebellis/One_Earth/wiki/Demonstration-Queries-and-Graphs) 

## GraphTalker Dialogs
Currently we've modeled the Bioregions along with longitude and langitude data from OneEarth modeled with geoSPARQL. We created the ontologies using the Protégé ontology editor from Stanford University with some help from ChatGPT. To test and demonstrate what's been developed so far, we loaded all the models into one AllegroGraph repository and used AllegroGraph's GraphTalker to ask questions of the ontology. The following are two examples from these GraphTalker dialogs:
1. [Test Dialog](https://drive.google.com/file/d/1lp-oMURhE-1JggT4-7esNzGio34gG_-w/view?usp=sharing). This was done primarily to test the ontology. Hence it is a bit more detailed and includes questions where we expected no answers and wanted to be sure the LLM wasn't hallucinating. 
2. [Example Dialog 1: Bioregions and geo spatial reasoning](https://drive.google.com/file/d/1wGFzCHPtQBL2qH8fAT1TAo7aWpiA39EI/view?usp=sharing). This is more of a "demo" of what's been built so for. It shows the different OneEarth concepts, reasoning with geoSPARQL and integration with What3Words. 
3. Note: the first 2-3 queries here are the same as the previous example but after the second or third question it gets into other topics: [Example Dialog 2: Solutions and geo spatial reasoning](https://github.com/mdebellis/One_Earth/blob/main/documentation/Graph_Talker_Dialog3_Solutions_and_geoSPARQL.pdf)

