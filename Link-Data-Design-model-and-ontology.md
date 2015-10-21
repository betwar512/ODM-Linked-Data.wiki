##Design model and ontology 

  Each generated file complement the related linked file in manner of ODM instruction.
Each group includes 3 type of Model as smaller Graphs: Variable, Cardio, Observation.
  
   The cardio Model holds type owl:datatypeProperty as Triples , defining all the properties by serializing ODM .xml file .

     cardiovitalsigns:ReadingsBodyPart
      a       owl:DatatypeProperty ;
      rdfs:comment "The body part from which the Vital Signs readings are taken" ;
      rdfs:domain "VitalSignObservable" ;
      rdfs:isDefinedBy "http://aehrc-ci.it.csiro.au/cardio/lcdc/clinical/vital/def/cardio-vital" ;
      rdfs:label "ReadingsBodyPart" ;
      rdfs:range xsd:string ;
      dc:identifier "I_VITAL_READINGSBODYPART" , "I_VITAL_READINGSBODYPART_8890" ;
      dc:source "cardio" ;
      lcdccore:themeId <http://purl.org/sstats/lcdc/id/theme/vital> ;
      lcdcodm:basedOn <http://aehrc-ci.it.csiro.au/cardio/lcdc/id/variable-def#I_VITAL_READINGSBODYPART> ,         <http://aehrc-ci.it.csiro.au/cardio/lcdc/id/variable-def/I_VITAL_READINGSBODYPART_8890> . 

  Each property belonging to resource (Type DataType) provides piece of content about that defined resource.
  Lcdcodm:basedOn provides the link to each relevant triple in Variable Model. 

  The variable graph defines the metadata for each item, and recognises as variable definition.

     <http://aehrc-ci.it.csiro.au/cardio/lcdc/id/variable-def#I_VITAL_READINGSBODYPART>
      a       lcdccore:VariableDefinition ;
      rdfs:comment "The body part from which the Vital Signs readings are taken" ;
      rdfs:isDefinedBy "http://aehrc-ci.it.csiro.au/cardio/lcdc/id/variable-def" ;
      rdfs:label "ReadingsBodyPart" ;
      dc:source "cardio" ;
      lcdccore:themeId <http://purl.org/sstats/lcdc/id/theme/vital> ;
      lcdccore:variableDefinitionKey
              "ReadingsBodyPart"^^lcdccore:variabledefinitioncode ;
      lcdcodm:ItemOid "I_VITAL_READINGSBODYPART"^^lcdcodm:itemcode ;
      lcdcodm:dataType "text"^^xsd:string ;
      lcdcodm:formOid "F_VITALSIGNSCL_V10"^^lcdcodm:formcode ;
      lcdcodm:itemGroupOid
              "IG_VITAL_CONTEXT"^^lcdcodm:itemgroupcode ;
      lcdcodm:repeating "false"^^xsd:boolean .



 The Observation model keeps all triples containing the values belonging to each study subject at each event. Each resource holds properties with values with specific datatype defined in cardio model.
 The second resource defined in observation model is code list relevant to information in observation model. Each one provides extra information about the value, if value is coming from code list defined in ODM standard.

      <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vitalsigns/phase/SE_HOME9/subject/SS_9>
       lcdccore:themeId               <http://purl.org/sstats/lcdc/id/theme/vitalsigns> ;
       cardiovitalsigns:ReadingsTakenBy  cardiovitalsigns:ReadingsTakenBy936-Patient ;
        cardiovitalsigns:HeartRate     76 ;
        cardiovitalsigns:ReadingsBodyPosition  cardiovitalsigns:ReadingsBodyPosition938-Sitting ;
        cardiovitalsigns:SystolicBP    122 ;
        cardiovitalsigns:DiastolicBP   81 ;
        lcdccore:phase                 "http://purl.org/sstats/lcdc/id/phase/SE_HOME9" ;
        cardiovitalsigns:ReadingsBodyPart  cardiovitalsigns:ReadingsBodyPart937-LeftUpperArm ;
        lcdccore:subject               "http://purl.org/sstats/lcdc/id/subject/SS_9" ;
        cardiovitalsigns:ReadingsTime  "10:30" ;
        rdf:type                       lcdcobs:Observation .

CodeList Resource :

     cardiomedic:MedicationRoute683-Vaginal
      a       skos:Concept , owl:Class ;
      rdfs:isDefinedBy "http://aehrc-ci.it.csiro.au/cardio/lcdc/clinical/medic/def/cardio-medic#" ;
      dc:description "vaginal" ;
      dc:identifier "11" ;
      dc:source "cardio" .



For more information about cardiovital Uri check the Uri table (Need table somewhere )
The resource in Observation model have three lcdccore properties, these are defining new ways to group data and defining dimensions for our data cube :
*	Theme
*	Phase
*	Subject  


By using each dimension user can look at the data from different view and group the data easier, for this matter we providing another graph model as a qb:slice resources to define each dimension resource into relevant graph.

 Slice example Resource by subject:

    <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/cs-slice/subject/SS_10>
      a       qb:Slice ;
      qb:observation <http://aehrc-             ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_CLINIC1/subject/SS_10> ,
      <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/medic/phase/SE_CLINIC1/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_CLINIC4/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_HOME2/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_HOME8/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/blood/phase/SE_CLINIC1/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/blood/phase/SE_CLINIC3/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_HOME6/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_HOME4/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/blood/phase/SE_CLINIC4/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_HOME9/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_CLINIC2/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/medic/phase/SE_CLINIC1/subject/SS_10/key/2> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_HOME7/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_HOME1/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_CLINIC3/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/blood/phase/SE_CLINIC2/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_HOME3/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/vital/phase/SE_HOME5/subject/SS_10> , <http://aehrc-ci.it.csiro.au/dataset/cardio/lcdc/20150713/theme/medic/phase/SE_CLINIC1/subject/SS_10/key/1> ;
      lcdccore:subject <http://purl.org/sstats/lcdc/id/subject/SS_10> .

LinkSet Graph:
 The linkset graph contains resources  that are responsible for mapping  each variable resource to the external ontology, snomed.for more information about snomed please refer to (http://www.ihtsdo.org/)

    <http://aehrc-ci.it.csiro.au/cardio/lcdc/id/variable-def#I_VITAL_WEIGHT_6650>
      rdfs:subPropertyOf <http://snomed.info/sct/32506021000036107/version/20150531/id/27113001> .

