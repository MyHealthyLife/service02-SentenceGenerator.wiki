# Sentence Generator Service

This service provides some useful tools to retrieve motivational sentences to stimulate the user to make some specific activities or reach his/her goals. Every sentence has a type, so to organize them in the service set. For instance, the service can be used from the upper layers to provide a motivational phrase, in order to stimulate the user to reach a specific number of steps during the day. This service exposes a series of methods to read and update the sentences (and their types) through a *SOAP* interface.

Look at: [https://service02-sentencegenerator.herokuapp.com/ws/sentences](https://service02-sentencegenerator.herokuapp.com/ws/sentences?wsdl) for the WSDL document.

## API documentation:
- readSentenceList():
This method returns a SentenceList object containing a list of all the sentences present in the database.

***

- readSentence(long **sentenceId**):
Given as input the identifier of the sentence, it returns a Sentence object containing the data of that particular sentence present in the database.

*Input parameters*:
- **sentenceId**: the identifier of the sentence that needs to be retrieved.

***

- createSentence(Sentence **sentence**):
Given as input a Sentence object, it creates a similar object in the database with the data provided by the requester. It will eventually return the Sentence object just created.
- deleteSentence(long **sentenceId**):
Given the identifier of a sentence, it deletes the Sentence object in the database associated with that particular identifier. It will eventually return the identifier of the object just deleted.
- updateSentence(Sentence **sentence**):
Given as input a Sentence object provided by the requester, tries to update the related sentence in the database. It will eventually return the same Sentence object (just updated)
- readRandomSentence():
This method returns a random sentence within all the ones present in the database. 
- readRandomSentenceByType(String **sentenceType**):
Given as input the string representation of the type of the sentence it performs a random filtered search and finally returns the randomly selected Sentence object.
- readSentenceTypeList():
It performs a simple query in the database to fetch all the available types already inserted. The list of types will eventually be returned to the client.
- createSentenceType(String **typeName**):
Given as input the string representation of the type of the sentence it creates a SentenceType object in the database. This object will eventually be returned to the client.
- setSentenceType(long **sentenceId**, long **typeId**):
Given as input the identifier of the Sentence object and the identifier of the SentenceType object it sets the type to that particular sentence. The Sentence object that will be updated will eventually be returned to the client.
- deleteSentenceType(long **typeId**):
Given as input the identifier of the SentenceType object it will perform a deletion operation in the database to delete that particular type. It will eventually return the identifier of the object just deleted.