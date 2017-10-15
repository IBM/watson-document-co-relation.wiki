# Umbrella SI Journey

Engineering Insights: Leverage IBM Watson and IBM Enterprise Cloud to deliver breakthrough insights with a cognitive approach across the Application Engineering Lifecycle

# Short Name

Watson Document Correlation

# Short Description

Correlate content across documents using Python NLTK and IBM Data Science Experience.

# Offering Type

Cognitive

# Introduction

Text analytics involves getting insights from text content in documents, books, social media and various other sources. A common requirement is to find the correlation of text content across sources to get a comprehensive picture. This journey uses Watson Natural Language Understanding, Python NLTK and Data Science Experience to build a graph of entities with attributes and its relationship with other entities, enabling the correlation of text content across various sources.

# Author

By [Vishal Chahal](https://developer.ibm.com/code/advocates/vishal-chahal/), [Balaji Kadambi](https://developer.ibm.com/code/advocates/balaji-kadambi/)

# Code

* https://github.com/IBM/watson-document-co-relation

# Demo

N/A

# Video

* https://youtu.be/vDCaBPhAr64

# Overview

In this developer journey we will use Jupyter notebooks in IBM Data Science experience(DSX) to correlate text content across documents with Python NLTK toolkit and IBM Watson Natural Language Understanding. The correlation algorithm is driven by an input configuration json that contains the rules and grammar for building the relations. The configuration json document can be modified to obtain better correlation results between text content across documents.

When the reader has completed this journey, they will understand how to:

* Create and run a Jupyter notebook in DSX.
* Use DSX Object Storage to access data and configuration files.
* Use IBM Watson Natural Language Understanding API to extract metadata from documents in Jupyter notebooks.
* Extract and format unstructured data using simplified Python functions.
* Use a configuration file to specify the co-reference and relations grammar.
* Store the processed output JSON in DSX Object Storage.

# Flow

![](https://github.com/IBM/watson-document-co-relation/blob/master/doc/source/images/architecture.png)

1. The documents of interest are stored in Bluemix Object Storage. 
2. The stored document content is in text format and is retrieved by the Jupyter Notebook for processing.
3. The Jupyter notebook hosted on IBM Data Science Experience(DSX) has all the processing logic for correlation of text content from the documents.
4. First the content from documents is sent to the Watson Natural Language Understanding(NLU) and a response is obtained.
5. Next the input configuration json to drive the correlation is retrieved from Object Storage. The Python NLTK module is used to generate keywords, POS tags, chunks, based on tag patterns specified in the confirguration file.
6. IBM Data Science Experience is powered by spark.
7. A graph of entities (with attributes) and inter relationships between them is built using the combined output from Watson NLU and Python NLTK. The input configuration drives the correlation algorithm. The output graph with the entities and relationships are stored back into Object Storage.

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

A challenge faced by businesses in the current scenario is the increase in the amount of unstructured data. This 
data could be from documents, websites, social media, E-mails and various other sources. It is becoming increasingly important to analyze the content and derive insights from them to help make informed business decisions and devise business strategy. 

Text analytics involves getting insights from text content. A common requirement is to find the correlation of text content across sources to get a comprehensive picture.

This journey demonstrates how IBM Data Science Experience with Watson Natural Language Understanding(NLU) text classification output and Python NLTK module output can be used to achieve correlation of content across documents using configurable rules and grammar that can drive the correlation. 
As part of the journey code, the rules and grammar for relation determination is available in the configuration file. The configuration file is extensible enabling us to add more rules and grammar with generic processing logic to get better correlation results.

View the entire [Correlation of text content across documents with IBM Watson Natural Understanding, Python NLTK and IBM Data Science experience] (https://github.com/IBM/watson-document-co-relation) Journey, including demos, code, and more!

# Links
* [NLTK](http://www.nltk.org/): NLTK is a leading platform for building Python programs to work with human language data.
* [NLTK Book](http://www.nltk.org/book/): Analyzing text with the Natural Language Toolkit.