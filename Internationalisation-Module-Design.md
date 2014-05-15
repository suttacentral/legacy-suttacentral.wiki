# 1 Overview

Since the beginning of February we have been exploring a number of possibilities regarding internationalisation of Sutta Central. The term internationalisation (often referred to as i18n—i then 18 letters and then n) means the design of software to allow translated versions (localisation or l10n) to be created either by the software developers themselves or interested groups wishing to make the software available in their own language. For instance, the Firefox browser instead of having a 'Bookmarks' menu item could have a word or words meaning the same thing in another language. The same is true for the whole graphical user interface (GUI) including menus, buttons, check boxes and so forth. Typically a user would find the download link for a localised Firefox install file and then download the whole program along with a complete set of localisations.
Sutta Central is slightly different in that it is a dynamic website. Rather than download an entire program along with its localisations instead the user visits a page and whatever information is needed for that page is retrieved and formatted into HTML. 
This document describes the design for a Python module for internationalisation of the Sutta Central website. In addition, the document describes two important use-cases for the module.

# 2 Localisation Architecture

The diagram below shows the various components and data flows needed to implement the localalisation changes to Sutta Central. Here I will describe each component separately.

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