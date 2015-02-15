## Entelekia Roadmap

#### M.V.P. Alpha
1. Create homepage with description of the project and link to the place-holder Explore page. 
	* ~~Tim: writes copy, draws layout~~
	* ~~Matthew: builds page, implements layout~~
	* Tim: tweaks CSS, finalizes design, puts in content and images

2. Create "Explore" page and tree-structured UI for browsing (shows both Opportunities and Resources)
	* ~~Tim: create drawing of UI~~
	* ~~Matthew: research best way to implement this (something simple, requiring little processing)~~
	* ~~Matthew: build the tree-structured UI~~ (TODO: need to add HTML5 canvas "lines")
	* Add pathways layer (sidebar?)

3. Build graph database with first draft of data model and populate with some test data.
	* Tim: finish drawing of data model
	* Tim: define a early set of "Topics" data (and their relationships) to let us test the UI 
	* Matthew: implement [Neo4j](https://github.com/versae/neo4j-rest-client)
	* Matthew: connect Explore UI to db

4. Create page template for opportunities and resources
	* Tim: Draw wireframe and design layout
	* ~~Matthew: Build page template~~

5. Create page template for Pathways
	* Tim: Draw wireframe and design layout
	* Matthew: Build page template

6. Create submission form page to add new resources to DB pending approval (Matthew)

7. Build event feed parsing and import tool to pull organization calendars and API feeds into DB.
	* Matthew: build functionality
	* Tim: contact and work with organizations to get access to RSS and API Keys.

8. Populate platform with content from 2 exemplary subject areas (Tim)