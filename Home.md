# Sentence Generator Service

This service provides some useful tools to retrieve motivational sentences to stimulate the user to make some specific activities or reach his/her goals. Every sentence has a type, so to organize them in the service set. For instance, the service can be used from the upper layers to provide a motivational phrase, in order to stimulate the user to reach a specific number of steps during the day. This service exposes a series of methods to read and update the sentences (and their types) through a *SOAP* interface.

Look at: [https://service02-sentencegenerator.herokuapp.com/ws/sentences](https://service02-sentencegenerator.herokuapp.com/ws/sentences?wsdl) for the WSDL document.

## API documentation:
- readSentenceList():

This method returns a SentenceList object containing a list of all the sentences present in the database.

***

- readSentence(long **sentenceId**):

Given as input the identifier of the [Sentence](#sentence), it returns a Sentence object containing the data of that particular sentence present in the database.

*Input parameters*:
- **sentenceId**: the identifier of the sentence that needs to be retrieved.

***

- createSentence(Sentence **sentence**):

This method creates a [Sentence](#sentence) object in the database with the data provided by the requester. It will eventually return the Sentence object just created.

*Input parameters*:
- **sentence**: The [Sentence](#sentence) object the remote user wants to store in the database

***

- deleteSentence(long **sentenceId**):

This method deletes the [Sentence](#sentence) object in the database associated with that particular identifier. It will eventually return the identifier of the object just deleted.

*Input parameters*:
- **sentenceId**: The identifier of the Sentence object the remote user wants to delete from the database

***

- updateSentence(Sentence **sentence**):

Given as input a [Sentence](#sentence) object provided by the requester, tries to update the related sentence in the database. It will eventually return the same Sentence object (just updated)

*Input parameters*:
- **sentence**: The stored [Sentence](#sentence) object the remote user wants to update in the database

***

- readRandomSentence():

This method returns a random [Sentence](#sentence) within all the ones present in the database. 
It does not require any input parameter.

***

- readRandomSentenceByType(String **sentenceType**):

Given as input the string representation of the type of the sentence it performs a random filtered search and finally returns the randomly selected [Sentence](#sentence) object.

*Input parameters*:
- **sentenceType**: The type of sentence the user wants to use to filter the random selection

***

- readRandomSentenceByTypeAndTrend(String **sentenceType**, Boolean **motive**):

Given as input the string representation of the type of the sentence and a boolean parameter that specifies if the trend should be positive or not it performs a random filtered search and finally returns the randomly selected [Sentence](#sentence) object.

*Input parameters*:
- **sentenceType**: The type of sentence the user wants to use to filter the random selection
- **motive**: The trend that influences the sentence text (true if positive trend)

***

- readSentenceTypeList():

It performs a simple query in the database to fetch all the available [SentenceType](#sentencetype) objects already inserted. The list of types will eventually be returned to the client.
It does not require any input parameter.

***

- createSentenceType(String **typeName**):

Given as input the string representation of the type of the sentence it creates a [SentenceType](#sentencetype) object in the database. This object will eventually be returned to the client.

*Input parameters*:
- **typeName**: A string representation of the name of the type the user wants to create

***

- setSentenceType(long **sentenceId**, long **typeId**):

Given as input the identifier of the [Sentence](#sentence) object and the identifier of the [SentenceType](#sentencetype) object it sets the type to that particular sentence. The Sentence object that will be updated will eventually be returned to the client.

*Input parameters*:
- **sentenceId**: The identifier of the Sentence object the remote user wants to assign an existing type
- **typeId**: The identifier of the SentenceType object the remote user wants to assign to an existing sentence

***

- deleteSentenceType(long **typeId**):

Given as input the identifier of the [SentenceType](#sentencetype) object it will perform a deletion operation in the database to delete that particular type. It will eventually return the identifier of the object just deleted.

*Input parameters*:
- **typeId**: The identifier of the type the user wants to delete from the database

***

## Object description:

- <a name="sentence"></a>**Sentence**:

This object represent a single sentence and contains:

- the id (identifier) of the sentence;
- the text of the sentence;
- the URL for the image related to that sentence;
- the [SentenceType](#sentencetype) reference for the type related to the sentence;

The *Sentence* object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.sentencegenerator.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" >

  <xs:element name="sentence" type="sentence"/>
  <xs:element name="sentenceType" type="sentenceType"/>

  <xs:complexType name="sentence">
    <xs:sequence>
      <xs:element name="idSentence" type="xs:long" minOccurs="0"/>
      <xs:element name="text" type="xs:string" minOccurs="0"/>
      <xs:element name="url" type="xs:string" minOccurs="0"/>
      <xs:element name="sentenceType" type="sentenceType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

  <xs:complexType name="sentenceType">
    <xs:sequence>
      <xs:element name="idSentenceType" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="motive" type="xs:boolean" minOccurs="0"/>
      <xs:element name="privateType" type="xs:boolean"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```

***

- <a name="sentencetype"></a>**SentenceType**:

This object represents the type related to a sentence and contains:

- the id (identifier) of the type;
- the name of the type;

This object is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.sentencegenerator.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0" >

  <xs:element name="sentenceType" type="sentenceType"/>

  <xs:complexType name="sentenceType">
    <xs:sequence>
      <xs:element name="idSentenceType" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="motive" type="xs:boolean" minOccurs="0"/>
      <xs:element name="privateType" type="xs:boolean"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```
***

- <a name="sentence_list"></a> **SentenceList**

This object contains a list of [Sentence](#sentence "") objects and it is defined by the following XML schema:

```xml
<xs:schema xmlns:tns="http://soap.sentencegenerator.myhealthylife/" xmlns:xs="http://www.w3.org/2001/XMLSchema" version="1.0">

  <xs:element name="sentences" type="sentenceList"/>
  <xs:element name="sentenceList" type="sentenceList"/>


  <xs:complexType name="sentence">
    <xs:sequence>
      <xs:element name="idSentence" type="xs:long" minOccurs="0"/>
      <xs:element name="text" type="xs:string" minOccurs="0"/>
      <xs:element name="url" type="xs:string" minOccurs="0"/>
      <xs:element name="sentenceType" type="sentenceType" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>

  <xs:complexType name="sentenceType">
    <xs:sequence>
      <xs:element name="idSentenceType" type="xs:long" minOccurs="0"/>
      <xs:element name="name" type="xs:string" minOccurs="0"/>
      <xs:element name="motive" type="xs:boolean" minOccurs="0"/>
      <xs:element name="privateType" type="xs:boolean"/>
    </xs:sequence>
  </xs:complexType>

  <xs:complexType name="sentenceList">
    <xs:sequence>
      <xs:element name="sentence" type="sentence" nillable="true" minOccurs="0" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>

</xs:schema>

```

