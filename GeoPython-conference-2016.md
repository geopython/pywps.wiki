## The new PyWPS-4: your Python based WPS server

PyWPS is an open source, light-weight, Python based, implementation of the Web Processing Service (WPS) standards. It provides users with a relatively seamless environment where to code geo-spatial functions and 
models that are readily exposed to the public through the WWW.

Coding started in 2006 and a steady stream of updates and new releases
followed. 

PyWPS-4 is complete re-write of the project, taking advantage of the state-of-the-art Python infrastructure in order to provide new useful features. The recent publication of the WPS version 2.0 - which brings forth important new functionalities - is also prompting this re-structuring of the code.

PyWPS-4 is a WSGI application independent from the server implementation; an abstract Server class is provided, serving as a bridge with the WSGI server. The PyWPS core code structure is now completely unbundled core functionality from services and processes. Among the Python libraries used are lxml - for XML parsing - and Multiprocessing - for asynchronous execution.

[Reference here the new REST API]

At this moment it is already able to parse POST and GET request against the WPS schema, offers storage mechanisms for process inputs and outputs and spawns processes to the background for asynchronous execution requests. It introduces safe validation of data inputs, based on common libraries and XML schemas. [What else does it do now?]

[Why should you use PyWPS? Instead of another WPS server?]