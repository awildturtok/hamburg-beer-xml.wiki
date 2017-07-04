Best Practice Guideline for the dataset “Kein Bier ohne Alster. Hamburg - Brauhaus der Hanse" 

The dataset holds 32 entries with a total of 129 images. The dataset is accessible online with this link: https://offenedaten.de/dataset/shmh-coding-da-vinci-nord-2016/resource/89083aa6-e45d-4acc-8522-876628033c79
 
In order to describe the data they use a lot of metadata in the LIDO schema. To name some of the attributes they cover:
* Object work type, e.g.: _Gemälde_
* Additional information about the work type, e.g.: _Städte/Orte/Gebäude (id.) (Malerei); Malerei_
* Title of the object, e.g.: _Gaststätte Zum alten Landhaus am Eppendorfer Marktplatz_
* Description of the object, e.g.: _Gemälde der Gaststätte "Zum alten Landhaus Johann Rieper". Abgebildet ist ein einstöckiges Fachwerkhaus im Hintergrund mit einem Restaurant-Vorbau und einem Biergarten im Vordergrund. Am Giebel des Restaurants Werbung für Bavaria-Bräu._
* Measurements of the object in different formats, e.g.: _Bildmaß: 85,5 x 150; Höhe, cm, 85,5, Breite, cm, 150, Bildmaß_
* Information about the author
* Information about the manufacturing location and manufacturing date of the object 
* Information about what kind of materials were used for the object
* Information about the Copyright and the Copyright holder.
* Links to the digital pictures of the objects
 
## Problems with the dataset: 
* The links to images in the data point to local paths that are not accessible online. One example from the dataset: M:\bilder_museumplus\MHG\Gemälde&Malerei\Malerei\1972/1972,46.jpg
    * There is a workaround where we can search for the images on _Wikimedia_ by using the title and the publisher. For this we have a crawler that finds the images. Doing this we are able to collect 74 from the original 129 images. 
* Dates are not well formatted, e.g.: _displayDate_ is _um 1904_ or _else_

### The data has some inconsistencies:
    * Sometimes the place can be found in the title or the title differs from the title that is given in the description. 
    * The order in which the name of a person is displaced can be _Prename Surname_ or _Surname, Prename_

## Suggestions to improve the dataset: 
* Change the links to local paths inside the XML-file to accessible links. This could be done by uploading all images to _Wikimedia_ and change the links in the XML-file so they point to the images on _Wikimedia_. 
* Check if the title and the title in the description are correct.
* Remove information about the place from the title, if it is not part of the title itself.
* Find a uniform format for writing a persons name, e.g. _Surname, Prename_.
* Find a uniform format for writing dates.