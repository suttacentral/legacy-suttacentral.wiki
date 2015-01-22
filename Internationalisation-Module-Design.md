# 1 Overview

Since the beginning of February we have been exploring a number of possibilities regarding internationalisation of Sutta Central. The term internationalisation (often referred to as i18n—i then 18 letters and then n) means the design of software to allow translated versions (localisation or l10n) to be created either by the software developers themselves or interested groups wishing to make the software available in their own language. For instance, the Firefox browser instead of having a 'Bookmarks' menu item could have a word or words meaning the same thing in another language. The same is true for the whole graphical user interface (GUI) including menus, buttons, check boxes and so forth. Typically a user would find the download link for a localised Firefox install file and then download the whole program along with a complete set of localisations.
Sutta Central is slightly different in that it is a dynamic website. Rather than download an entire program along with its localisations instead the user visits a page and whatever information is needed for that page is retrieved and formatted into HTML. 
This document describes the design for a Python module for internationalisation of the Sutta Central website. In addition, the document describes two important use-cases for the module.

# 2 Localisation Architecture

The diagram below shows the various components and data flows needed to implement the localisation changes to Sutta Central. Here I will describe each component separately.

![A diagram of the internationalization design.](https://raw.githubusercontent.com/suttacentral/suttacentral/master/design/i18n-map.jpg)

## 2.1 Localisation Source Files

A repository of source files containing the translations compiled from various sources. The files are to be editable by non-technical people wishing to add and edit localisation data. These files shall exist in the git repository.

## 2.2 Localisation Data Store

Like the In Memory Model, the localisation data needs to be retrieved quickly as each localised page-view will need many pieces of information in the language of the user. One option is to do as the In Memory Model does and read the entire collection of localised data into memory. However, Bhante Nandiya suggests the dataset may take up excessive amounts of RAM. One option is to import all the information into an SQLite database.

## 2.3 Localisation API

This is the interface provided to retrieve localisations from the localisation data store. Clients of the API need not know anything about how the data is stored or represented. It simply provides a small set of functions to retrieve localisations of individual data items. For instance, if we want to know the Hebrew translation for the name of sutta 118 of the Majjhima Nikaya we simply call a function of the API and pass it the unique identifier (UID) for the sutta and the user's language. The API then returns the translation as a simple Unicode string.

## 2.4 Textual Information Module (TIM)

This module has already been implemented by Bhante Nandiya. It trawls through the collection of texts and extracts information such as the name of individual suttas and their Volume and Page (often Vol/Page). The important thing here is that when the TIM has already inspected a text in a given language, the name of the text does not need to be translated, else we would end up with two possibly conflicting translations for the name of a sutta.

## 2.5 The In Memory Model (IMM)

Since the rewrite of Sutta Central in Python, much of the information originally retrieved from a MySQL database is now stored in a data structure kept in RAM at all times. The only relevance to us here is that the localised views will include data stored in the In Memory Model.

## 2.6 Localised Views

In this document we are mainly concerned with creating, modifying and retrieving localised data. Naturally we also want to display this data. The architecture so far described is agnostic in regards to what is actually shown when a person visits a localised page. As indicated in the diagram above, the view can include data from the localisation API, the Textual Information Module and the In Memory Model. 

## 2.7 Translator's Resource

Translators may vary in their technical ability. The translator's resource provides links to files containing the existing localisation data via a simple web page. The localisation data can then be updated and submitted to the Sutta Central team for deployment to the web server.

# 3 XML Source File Format

One issue that is central to internationalisation is how to store the localisations in each language. XML is one option:

```xml
<localisation language-code='en' type='name'>
    <name uid='dn1'>The Supreme Net</name>
    <name uid='dn2' in-tim='True'/>
</localisation>
```

Let us walk through this:

1. The root tag is named localisation and contains two attributes. The language-code attribute indicates that we are looking at a translation into English. The type attribute indicates what kind of information we are translating. At this point we have looked at translating the names of things and their descriptions. If this is the case, name is one type, description another.
2. As the type is 'name', we now look for child elements of the localisation element that are named name. Other elements are ignored.
3. For each name element, there is a uid attribute. This is required.
4. For each name element there is either some text within the element or an in-tim attribute with the value 'True'.
5. If the in-tim attribute exists, the Textual Information Model has the name (such as “The Fruits of the Holy Life” for the sutta with a UID of dn2.)
6. If the in-tim attribute does not exist, it is required that the name element contains text for the translation of the name. In our example, dn1 is given a name in English, but no actual text exists, thus the TIM knows nothing about it.
7. A name element could include both an in-tim attribute and the text itself. This would only be useful if a translator needs existing translations to work from. In that case no one would know that dn2 has a text with the name “The Fruits of the Holy Life”.

With this file structure, the names of the XML localisation files are irrelevant to the code that parses  them. The parser can simply take a directory full of XML files, read them in one by one and figure out where they belong in the data store.

# 4 Importing to the Data Store

Having chosen XML for the localisation source file format, we now need to look at how to provide that information to other parts of Sutta Central. The localisation API allows us to retrieve the data provided by the source files without client code needing to know anything about the format of these files, or how the data is made available in a timely fashion. 
The data store is required for read access to the localisation data. It will be accessed many times for each individual page view when the page is localised. Bhante Nandiya did look at a 'No-SQL' option – Elastic Search – but possibly it would not handle the volume of traffic we might expect.
SQLite is used in a couple of places already – the dictionary and search modules – but it is important to recognise that these data stores exist mainly to avoid using too much RAM and are built from scratch via the invoke command line tool. The localisation API need not expose anything relating to SQL and the source file format is independent of how we make the data available to the API. 
The importing process may work like this:

1. Drop old SQLite localisation database and create a new one.
2. Get the source file directory.
3. Parse each XML file. 
4. For any new type attribute in each file create a new table with that name (for example, a table called NAME.)
5. For each name element, check if the in-tim attribute exists.
6. If so, ignore the tag.
7. If it does not exist, get the uid attribute and text of the element and write it to the table.

The parsing of source files could be done either with the DOM or SAX parser. The former is simple to use but reads all data into a memory structure temporarily.  The SAX parser will deal with very large files using very little memory, but is more difficult to implement. Some sample SAX code in Python is available if desired.

# 5 Use Cases

The following Use-Cases describe the interaction of a user with Sutta Central. In particular they show how the localisation architecture supports this interaction.

## 5.1 A Visitor Views the English Digha Nikaya Division Page

Alice, a German woman, is interested in the various suttas of the Digha Nikaya. She would like to see what suttas are available in her mother tongue.

1. Alice types this URL into a browser: `http://de.suttacentral.net/dn`
2. The controller script (show.py) determines that the page requested is the Digha Nikaya division view localised in the German Language.
3. The controller script instantiates a localised view object.
4. The localised view uses the localised division Jinja template and collates the necessary information from the In Memory Model, the Textual Information Model and the Localisation API.
5. For each piece of text that could possibly be translated, the view consults first the Textual Information Model, then the localisation API and finally if no translation exists, the untranslated text from the In Memory Model.
6. The view uses the information collated and displays the page with the following displayed in German: 
    * Column headers such as 'Identifier' and 'Vol/Page'.
    * Collection name in table caption.
    * Division name in table caption.
    * Vagga names.
    * Vagga descriptions.
    * Sutta Names.
    * Sutta Descriptions.

## 5.2 A Translator Updates the Digha Nikaya Names

Bob, a Russian man, is part of a team working to translate the various texts on Sutta Central into the Russian language. The team has already added the names and descriptions of half the suttas in the Digha Nikaya to the Sutta Central website. Bob wishes to translate the names of the remaining suttas.

1. Bob visits `http://suttacentral.net/localisation/`
2. He is presented with a table with the column being the type of information to translate and each row a different language. There is also an option to add translations for languages with no existing data, but Bob is not interested in that.
3. Bob clicks the link ru_names.xml in the names column and Russian row.
4. The browser prompts Bob to download the file and he saves it to his laptop hard drive.
5. Bob opens the file and sees that a number of texts are now marked in-tim.
6. Bob emails his friend Carl. Carl tells him that yes, there are several new translations of Digha Nikaya suttas in Russian. The Textual Information Model now knows about this.
7. Bob sees that there are only a few missing names now. 
8. Again he visits the localisation page and now downloads en_names.xml
9. Bob sees many names with both  in-tim and the English names 
10. He now translates each missing Russian name from the English equivalent.
11. Bob circulates the new translations for comments and finally emails the updated ru_names.xml file to the Sutta Central administrator.
12. The administrator replaces the existing Russian localisation file with the new one from Bob and commits it to GIT.
13. The administrator runs the appropriate invoke command and the data is committed to the data store.
14. Bob views the page `http://ru.suttacentral.net/dn` and is satisfied with the results.

#6 International Content

There are three main categories of content for each of the target languages.

 - Translated texts
 - Site text (navigation, introduction, and so on)
 - Descriptions (of suttas, collections, and so on)

Of these, the first is ongoing. We hope to have the bulk of the available translated texts, in roughly 30 languages, available on SC by mid-2015. After that, it will be mainly maintenance. When the new translations are ready, we hope to gradually expand the base of translations and develop a whole new generation of translations.

Regarding the site text, there is not all that much of it. It would probably be good to divide it up to basic/optional; things like the Help page are going to be used by very few people, we hope! We have contacts in pretty much all the relevant languages, so it would definitely be possible to seek volunteers to do this. 

However, it may be better to pay for professional translation, simply because managing the volunteers is likely to take more time than it's worth. Going rate is something like 20c/word. So assume there is 1000 words (this is just a guess), it's $200/language. Times 30 languages is $6000. Not cheap, but maybe worth considering, at least for the basic stuff, then get volunteers to fill up the less critical things.

Regarding descriptions, these can be sourced or created in various ways. It will be best to start with the low-hanging fruit and work on from there. Descriptions will be of most use to people who are new to the suttas; it is therefore much more important to cover the kinds of things that newbies will be interested in; practically this means DN and MN. Many of the existing sites in various languages have descriptions already, and in such cases it will usually not be too difficult to adapt these for SC. So the way to start will be to source as many descriptions as possible for DN and MN suttas from extant sites. The descriptions can be filled out by volunteers and so on. Ultimately it would be nice to have descriptions of every *thing* on the site, including vaggas, samyuttas, nipatas, and so on; basically every entity that is representable by a URL. This will, of course, never be fully achieved, but we just need to make a start.

#7 UI

Thought should be given to the best UI. A good example is Wikipedia. On first arrival you are presented with a full-screen splash page, with some common languages, basic data on them, a search box, etc. Once you've chosen your language you will then see that by default. You can always choose a new version or see the Expert view; this should probably be available in the footer, as it will be used rarely. A mockup of the splash page is available here: https://github.com/suttacentral/suttacentral/blob/master/design/SC_splash.html
