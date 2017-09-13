# Umbrella SI Journey

Engineering Insights: Leverage IBM Watson and IBM Enterprise Cloud to deliver breakthrough insights with a cognitive approach across the Application Engineering Lifecycle

# Short Name

Watson Document Correlation

# Short Description

Correlate content across documents using Python NLTK and IBM Data Science Experience.

# Offering Type

Cognitive

# Introduction

Text analytics applies analytics tools to get insights from text content in documents, books, social media etc. It is possible that the text content across documents are related. There is a need to know how the text content across documents are related. This journey uses Python NLTK, Watson NLU and Data Science Experience to build a knowledge graph of entities with attributes and its relationship with other entities, enabling the correlation of text content across documents.

# Author

By [Vishal Chahal](https://developer.ibm.com/code/advocates/vishal-chahal/), [Balaji Kadambi](https://developer.ibm.com/code/advocates/balaji-kadambi/)

# Code

* https://github.com/IBM/watson-document-co-relation

# Demo

N/A

# Video

* https://youtu.be/kp8dcM9AKrA

# Overview

In this journey we show you how to use Python NLTK, Watson NLU and IBM Data Science Experience to correlate text content across documents. A configuration json document containing the rules for co-referencing and relation building is taken as input by IBM Data Science Experience. The configuration json document can be modified to obtain better results and correlation insights into the text content. 

When the reader has completed this journey, they will understand how to:
* Create and run a Jupyter notebook in DSX.
* Use DSX Object Storage to access data and configuration files.
* Use Python NLTK, IBM Watson Natural Language Understanding API to extract metadata from a document in Jupyter notebooks.
* Extract and format unstructured data using simplified Python functions.
* Use a configuration file to build configurable and layered classification grammar.
* Use the combination of grammatical classification and regex patterns from a configuration file to classify word token classes.
* Store the processed output JSON in DSX Object Storage.

# Flow

![](https://github.com/IBM/watson-document-classifier/blob/master/doc/source/images/architecture.png)

* The documents that require analysis are stored in Bluemix Object Storage. 
* The python code retrieves the document content from Object storage and also the configuration json. 
* The document contents are sent to the Watson NLU and a response is obtained.
* Python NLTK module is used to parse the document and generate keywords, POS tags, and chunks, based on tag patterns.
* The configuration json is read and the domain specific keywords and attributes are classified.
* The response from NLU is augmented with the results from python code.
* The final document classification and attribution is stored in Object storage for further consumption and processing.

# Included components

* [IBM Data Science Experience](https://www.ibm.com/bs-en/marketplace/data-science-experience): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.
* [Bluemix Object Storage](https://console.ng.bluemix.net/catalog/services/object-storage/?cm_sp=dw-bluemix-_-code-_-devcenter): A Bluemix service that provides an unstructured cloud data store to build and deliver cost effective apps and services with high reliability and fast speed to market.
* [Watson Natural Language Understanding](https://www.ibm.com/watson/developercloud/natural-language-understanding.html): Natural language processing for advanced text analysis.

# Featured technologies

* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate your systems more effectively.
* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.
* [Data Science](https://developer.ibm.com/code/technologies/data-science/): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.
* [Cognitive](https://developer.ibm.com/watson/): Watson is a cognitive technology that can think like a human.
* [Analytics](https://developer.ibm.com/code/technologies/analytics/): Analytics delivers the value of data for the enterprise.

# Blog
Text classification is used to derive insights from unstructured text. The Natural Language Processing (NLP) toolkits that are currently available classify text based on the standard corpus of data that has been used to train the toolkit. In order to classify unstructured text in new domains, the toolkit has to be trained with new data so that the desired text classification is achieved. It is a common problem to find insufficient or no documents in new domains to train the toolkit. 

This journey demonstrates how Watson Natural Language Understanding(NLU) text classification output can be augmented to achieve desired text classification results using domain specific configuration files. The IBM Data Science Experience environment with the Python NLTK toolkit has been used to process the configuration file and augment the response from Watson NLU. 

As part of the journey code, the classification rules based on keyword tagging and regular expression tagging is available in the configuration file.  The configuration file is extensible enabling us  to add more domain specific classification rules with generic processing logic.
View the entire [Augmented Classification of text with Watson Natural Language Understanding and IBM Data Science experience] (https://github.com/IBM/watson-document-classifier) Journey, including demos, code, and more!

# Links
* [NLTK](http://www.nltk.org/): NLTK is a leading platform for building Python programs to work with human language data.
* [NLTK Book](http://www.nltk.org/book/): Analyzing text with the Natural Language Toolkit.