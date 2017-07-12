# Overview of our application

With the dataset "Kein Bier ohne Alster. Hamburg – Brauhaus der Hanse" from the Coding da Vinci Hackathon we build a web application with an interactive timeline where the user can see the history of beercrafting in Hamburg.

For our application we used following architecture: 

[[https://github.com/awildturtok/hamburg-beer-xml/blob/master/.wiki_resources/architecture.png|alt=architecture]]


We got the data in the LIDO format. For our purposes we only needed a few of the attributes described in the XML File. Therefore we decided to transform it via [our own XSLT transformation](https://github.com/awildturtok/hamburg-beer-xml/blob/master/xml/beer.xsl) into our XML format. We kept attributes like title, date, location and description. 

We wrote a [XSD file](https://github.com/awildturtok/hamburg-beer-xml/blob/master/xml/beer.xsd) that can be used to check if the XML file that will be used for our XML database is in our XML format. 

We had some problems with the original LIDO file. The image links pointed to local paths that we could not access. Therefore we wrote a [crawler](https://github.com/awildturtok/hamburg-beer-xml/blob/master/utils/Crawler.py) in python that finds the images on Wikimedia. We were able to retrieve 74 from the original 129 images. Since the data only has 32 entries, the 74 images were enough for our application and almost every entry had at least one image.

After that we had to replace the links in the original LIDO file with our new links to the images that we found. For that we wrote another [script](https://github.com/awildturtok/hamburg-beer-xml/blob/master/utils/lidoXmlUrlModifier.gsh) that used a lot of very specific heuristics.

We used BaseX for the server and the database. We stored our data in a database and made it accessible with a REST API. 

For our Frontend we used HTML/CSS/JS with Bootstrap. Our main page is a timeline that has the entries ordered by their date. By clicking on one of the entries in the timeline the user gets to the detail view of that entry. There he can see the title, all the images to the entries, the description and if availabe additional information. The additional information we gathered by using RDFa and SPARQL. We wrote our own lightweight SPARQL API for that. We had some problems with the EUROPEANA SPARQL endpoint and the dataset (described in our [Best Practice Guideline](https://github.com/awildturtok/hamburg-beer-xml/wiki/Best-Practice-Guideline)).