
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

1.Use nouns but no verbs
========================

**Use RESTful URLs and actions**

> If there's one thing that has gained wide adoption, it's RESTful principles. These were first introduced by Roy Fielding in Chapter 5 of his dissertation on network based software architectures.<br>
> The key principles of REST involve separating your API into logical resources. These resources are manipulated using HTTP requests where the method (GET, POST, PUT, PATCH, DELETE) has specific meaning.<br>
> <br>
> For an easy understanding use this structure for every resource:<br>
> <br>
> But what can I make a resource? Well, these should be nouns (not verbs!) that make sense from the perspective of the API consumer. Although your internal models may map neatly to resources, it isn't necessarily a one-to-one mapping. The key here is to not leak irrelevant implementation details out to your API! <br>
> <br>
> Once you have your resources defined, you need to identify what actions apply to them and how those would map to your API. RESTful principles provide strategies to handle CRUD actions using HTTP methods mapped as follows:<br>
> <br>
> GET /tickets        - Retrieves a list of tickets<br>
> GET /tickets/12     - Retrieves a specific ticket<br>
> POST /tickets       - Creates a new ticket<br>
> PUT /tickets/12     - Updates ticket #12<br>
> PATCH /tickets/12   - Partially updates ticket #12<br>
> DELETE /tickets/12  - Deletes ticket #12<br>
> The great thing about REST is that you're leveraging existing HTTP methods to implement significant functionality on just a single /tickets endpoint. There are no method naming conventions to follow and the URL structure is clean & clear.<br>
> <br>
> **Do not use verbs**<br>
> <br>
> /getAllCars<br>
> /createNewCar<br>
> /deleteAllRedCars<br>
> <br>
> Use PUT, POST and DELETE methods  instead of the GET method to alter the state.<br>
> **Do not use GET for state changes**<br>
> <br>
> GET /users/711?activate or<br>
> GET /users/711/activate<br>
> <br>
> **Updates & creation should return a resource representation**<br>
> <br>
> A PUT, POST or PATCH call may make modifications to fields of the underlying resource that weren't part of the provided parameters (for example: created_at or updated_at timestamps). To prevent an API consumer from having to hit the API again for an updated representation, have the API return the updated (or created) representation as part of the response.<br>
> <br>
> In case of a POST that resulted in a creation, use a HTTP 201 status code and include a Location header that points to the URL of the new resource.<br>
> <br>
> **Overriding the HTTP method**<br>
> <br>
> Some HTTP clients can only work with simple GET and POST requests. To increase accessibility to these limited clients, the API needs a way to override the HTTP method. Although there aren't any hard standards here, the popular convention is to accept a request header X-HTTP-Method-Override with a string value containing one of PUT, PATCH or DELETE.<br>
> <br>
> Note that the override header should only be accepted on POST requests. GET requests should never change data on the server!<br>

2.Endpoint name be singular or plural?
======================================

> The keep-it-simple rule applies here. Although your inner-grammatician will tell you it's wrong to describe a single instance of a resource using a plural, the pragmatic answer is to keep the URL format consistent and always use a plural. Not having to deal with odd pluralization (person/people, goose/geese) makes the life of the API consumer better and is easier for the API provider to implement (as most modern frameworks will natively handle /tickets and /tickets/12 under a common controller).<br>
> Do not mix up singular and plural nouns. Keep it simple and use only plural nouns for all resources.<br>
> <br>
> /cars instead of /car<br>
> /users instead of /user<br>
> /products instead of /product<br>
> /settings instead of /setting<br>

3.Deal with relations? 
======================

> If a relation can only exist within another resource, RESTful principles provide useful guidance. 
> Let's look at this with an example. A ticket consists of a number of messages. These messages can be logically mapped to the /tickets endpoint as follows:<br>
> <br>
> GET /tickets/12/messages - Retrieves list of messages for ticket #12<br>
> GET /tickets/12/messages/5 - Retrieves message #5 for ticket #12<br>
> POST /tickets/12/messages - Creates a new message in ticket #12<br>
> PUT /tickets/12/messages/5 - Updates message #5 for ticket #12<br>
> PATCH /tickets/12/messages/5 - Partially updates message #5 for ticket #12<br>
> DELETE /tickets/12/messages/5 - Deletes message #5 for ticket #12<br>
> <br>
> Alternatively, if a relation can exist independently of the resource, it makes sense to just include an identifier for it within the output representation of the resource. <br>
> The API consumer would then have to hit the relation's endpoint. However, if the relation is commonly requested alongside the resource, the API could offer functionality to automatically embed the relation's representation and avoid the second hit to the API.<br>
> If a resource is related to another resource use subresources.<br>
> <br>
> GET /cars/711/drivers/ Returns a list of drivers for car 711<br>
> GET /cars/711/drivers/4 Returns driver #4 for car 711<br>


4.Actions that don't fit into CRUD operations?
==============================================

> This is where things can get fuzzy. There are a number of approaches:<br>
> <br>
> Restructure the action to appear like a field of a resource. This works if the action doesn't take parameters. For example an activate action could be mapped to a boolean activated field and updated via a PATCH to the resource.<br>
> Treat it like a sub-resource with RESTful principles.<br> For example, GitHub's API lets you star a gist with PUT /gists/:id/star and unstar with DELETE /gists/:id/star.<br><br>
> Sometimes you really have no way to map the action to a sensible RESTful structure. For example, a multi-resource search doesn't really make sense to be applied to a specific resource's endpoint.<br> In this case, /search would make the most sense even though it isn't a resource.<br> This is OK - just do what's right from the perspective of the API consumer and make sure it's documented clearly to avoid confusion.<br>


5.Pretty print & ensure gzip is supported
=========================================

> An API that provides white-space compressed output isn't very fun to look at from a browser. Although some sort of query parameter (like ?pretty=true) could be provided to enable pretty printing, an API that pretty prints by default is much more approachable. The cost of the extra data transfer is negligible, especially when you compare to the cost of not implementing gzip.<br>
> <br>
> Consider some use cases: What if an API consumer is debugging and has their code print out data it received from the API - It will be readable by default. Or if the consumer grabbed the URL their code was generating and hit it directly from the browser - it will be readable by default. These are small things. Small things that make an API pleasant to use!
> The output files have the following sizes:<br>
> <br>
> without-whitespace.txt - 1252 bytes<br>
> with-whitespace.txt - 1369 bytes<br>
> without-whitespace.txt.gz - 496 bytes<br>
> with-whitespace.txt.gz - 509 bytes<br>
> <br>
> In this example, the whitespace increased the output size by 8.5% when gzip is not in play and 2.6% when gzip is in play. On the other hand, the act of gzipping in itself provided over 60% in bandwidth savings. Since the cost of pretty printing is relatively small, it's best to pretty print by default and ensure gzip compression is supported!<br>
> <br>
> To further hammer in this point, Twitter found that there was an 80% savings (in some cases) when enabling gzip compression on their Streaming API. Stack Exchange went as far as to never return a response that's not compressed!<br>





