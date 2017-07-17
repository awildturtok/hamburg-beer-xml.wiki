# Overview of our application

With the dataset ["Kein Bier ohne Alster. Hamburg – Brauhaus der Hanse"](https://offenedaten.de/dataset/shmh-coding-da-vinci-nord-2016/resource/89083aa6-e45d-4acc-8522-876628033c79) from the Coding da Vinci Hackathon we build a web application with an interactive timeline where the user can see the history of beercrafting in Hamburg.

For our application we used following architecture: 

[[https://github.com/awildturtok/hamburg-beer-xml/blob/master/.wiki_resources/architecture.png|alt=architecture]]

## Getting the images 

We had some problems with the [original LIDO file](https://offenedaten.de/dataset/9c647f6b-946b-4dfd-a3a1-33649e5e4b31/resource/89083aa6-e45d-4acc-8522-876628033c79/download/lido-exportmuseumfuerhamburgischegeschichte.xml). The image links pointed to local paths that we could not access. Therefore we wrote a [crawler](https://github.com/awildturtok/hamburg-beer-xml/blob/master/utils/Crawler.py) in python that finds the images on Wikimedia. We were able to retrieve 74 from the original 129 images. Since the data only has 32 entries, the 74 images were enough for our application and almost every entry had at least one image.

After that we had to replace the links in the original LIDO file with our new links to the images that we found. For that we wrote another [script](https://github.com/awildturtok/hamburg-beer-xml/blob/master/utils/lidoXmlUrlModifier.gsh) that used a lot of very specific heuristics.

## Transforming the dataset into our XML format

We got the [data](https://offenedaten.de/dataset/9c647f6b-946b-4dfd-a3a1-33649e5e4b31/resource/89083aa6-e45d-4acc-8522-876628033c79/download/lido-exportmuseumfuerhamburgischegeschichte.xml) in the LIDO format. For our purposes we only needed a few of the information described in the XML File. Therefore we decided to transform it via [our own XSLT transformation](https://github.com/awildturtok/hamburg-beer-xml/blob/master/xml/beer.xsl) into our XML format. We kept information like title, date, location and description and sort the records by the element `earliestDate` (as you can see in the snipped below in tag `<xs:sort>`). 

Here is a snippet from our [XSL file](https://github.com/awildturtok/hamburg-beer-xml/blob/master/xml/beer.xsl):
```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <xs:stylesheet version="1.0"
    xmlns:xs="http://www.w3.org/1999/XSL/Transform"
    xmlns:lido="http://www.lido-schema.org">
    
        <xs:output omit-xml-declaration="yes" indent="yes"/>
        <xs:template match="text()|@*">
        <xs:apply-templates/>
        </xs:template>

        <xs:template match="/lido:lidoWrap">
            <artifacts>
                <xs:for-each select="lido:lido">
                    <xs:sort select="lido:descriptiveMetadata/lido:eventWrap/lido:eventSet/lido:event/lido:eventDate/lido:date/lido:earliestDate" data-type="number" />
                    <artifact>
                        <xs:apply-templates />
                    </artifact>
                </xs:for-each>
            </artifacts>
        </xs:template>

        <xs:template match="lido:descriptiveMetadata/lido:objectClassificationWrap/lido:objectWorkTypeWrap/lido:objectWorkType[@lido:type = 'Objektbezeichnung']">
            <type><xs:value-of select="normalize-space(lido:term)" /></type>
        </xs:template>
```
Here is a snippet from our [clean XML file](https://github.com/awildturtok/hamburg-beer-xml/blob/master/utils/clean.xml):
```xml    
    <artifacts xmlns:lido="http://www.lido-schema.org">
      <artifact>
        <type>Gefäß</type>
        <title>Kugelförmige dunkle Amphore mit zwei kleinen Henkeln</title>
        <location>
          <name>Museum für Hamburgische Geschichte, Hamburg</name>
          <inventoryNr>1965,47</inventoryNr>
        </location>
        <description>Ein Kugeltopf mit zwei Henkeln und einem Spundloch aus Ton in dem Bier gebraut wurde.</description>
        <actors/>
        <dates>
          <displayDate>12./13. Jahrhundert</displayDate>
          <earliestDate>1150</earliestDate>
          <latestDate>1250</latestDate>
        </dates>
        <urls>
          <url>https://upload.wikimedia.org/wikipedia/commons/2/22/Objektbild_1965-47_002.jpg</url>
          <url>https://upload.wikimedia.org/wikipedia/commons/1/1b/Objektbild_1965-47_001.jpg</url>
        </urls>
      </artifact>
    ...
```
We wrote a [XSD file](https://github.com/awildturtok/hamburg-beer-xml/blob/master/xml/beer.xsd) that can be used to check if the XML file that will be used for our XML database is in our XML format. 

## Backend and Frontend

We used BaseX for the server and the database. We stored our data in a database and made it accessible with a REST API. We hosted the server inside a docker container. 

For our Frontend we used HTML/CSS/JS with Bootstrap. Our main page is a timeline that has the entries ordered by their date. By clicking on one of the entries in the timeline the user gets to the detail view of that entry. There he can see the title, all the images to the entries, the description and if availabe additional information. The additional information we gathered by using RDFa (including the Dublin Core) and SPARQL. We used [sparql-client](https://www.npmjs.com/package/sparql-client) for the SPARQL requests. We had some problems with the EUROPEANA SPARQL endpoint and the dataset (described in our [Best Practice Guideline](https://github.com/awildturtok/hamburg-beer-xml/wiki/Best-Practice-Guideline)).

Here is a screenshot of the timeline: 
[[https://github.com/awildturtok/hamburg-beer-xml/blob/master/.wiki_resources/timeline.PNG|alt=timeline]]

Here is a screenshot of the detail view: 
[[https://github.com/awildturtok/hamburg-beer-xml/blob/master/.wiki_resources/detailview.PNG|alt=detailview]]