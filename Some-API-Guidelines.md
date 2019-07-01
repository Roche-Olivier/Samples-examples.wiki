
RESOURCES:
==========

JSON API Latest Specification (v1.0)
http://jsonapi.org/format/

Best Practices for Designing a Pragmatic RESTful API<br>
http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api

JSON API documents are defined in JavaScript Object Notation (JSON) [RFC7159].
https://tools.ietf.org/html/rfc7159

Here are some extract that i found helpful:

Introduction
============

JSON API is a specification for how a client should request that resources be fetched or modified, and how a server should respond to those requests.

JSON API is designed to minimize both the number of requests and the amount of data transmitted between clients and servers. This efficiency is achieved without compromising readability, flexibility, or discoverability.

JSON API requires use of the JSON API media type (application/vnd.api+json) for exchanging data.

Key requirements for the API
============================

> Many of the API design opinions found on the web are academic discussions revolving around subjective interpretations of fuzzy standards as opposed to what makes sense in the real world.<br>
My goal with this post is to describe best practices for a pragmatic API designed for today's web applications. 
<br><br>
 To help guide the decision making process, I've written down some requirements that the API must strive for:<br>
 -It should use web standards where they make sense<br>
 -It should be friendly to the developer and be explorable via a browser address bar<br>
 -It should be simple, intuitive and consistent to make adoption not only easy but pleasant<br>
 -It should provide enough flexibility to power majority of the UI<br>
 -It should be efficient, while maintaining balance with the other requirements<br>
 -An API is a developer's UI - just like any UI, it's important to ensure the user's experience is thought out carefully!<br>

Mock Responses
--------------

> It is suggested that each resource accept a 'mock' parameter on the testing server. Passing this parameter should return a mock data response (bypassing the backend).<br>
Implementing this feature early in development ensures that the API will exhibit consistent behavior, supporting a test driven development methodology.<br>
Note: If the mock parameter is included in a request to the production environment, an error should be raised.

