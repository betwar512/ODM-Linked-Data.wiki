#Classes instruction:

###ItemDetail Class:
 
  Custom deta transfer object, populated by information provided in ODM file for each item and appended into the list to use in generating different graphs. The itemDetal includes property inline with ODM format naming convention.

###JaxBinder Class: 
  
  JaxBinder is responsible for serializing Xml object to java objects in package org.cdisc.ns.odm.v1 .This class have multiple functions to capture specific data out of ODM file such as metadata , study , clinical data .for more information please refer to javaDocs .



###CustomModel :
Each custom model class contain one or more static function to generate name graphs from ODM file and add it to the main graph. For more information please refer to apache Jena ModelMaker class.


###CSVHelpser Class:

Csv Helper class uses OpenCSV library to pull extra content into the model.

###UriCustomHelper: 
This class defines static strings for defined uri used in this system .

#LCDC Package :

lcdc package contains all the extra vocabuliries used in this system for more information for each vocabulary please read the ontology on top of each class. Each ontology carefully designed by CSIRO researcher .


