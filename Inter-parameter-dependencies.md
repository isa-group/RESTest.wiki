# Table of contents
1. [What are inter-parameter dependencies?](#what-are-inter-parameter-dependencies)
1. [IDL: describing inter-parameter dependencies](#idl-describing-inter-parameter-dependencies)
1. [IDL4OAS: including dependencies in an OAS document](#idl4oas-including-dependencies-in-an-oas-document)

# What are inter-parameter dependencies?

Inter-parameter dependencies are **constraints that restrict the way in which two or more input parameters can be combined to form valid calls to some API operation**. For example, the documentation of the search operation of the YouTube API states that, when using the `videoDefinition` parameter, the `type` parameter must be set to `video`, otherwise a 400 status code ("bad request") is returned:

![Inter-parameter dependency in YouTube](https://github.com/isa-group/RESTest/raw/develop/docs/youtube-dep.png)

# IDL: describing inter-parameter dependencies

Automatically generating test cases without managing inter-parameter dependencies is hardly possible in practice. To approach this issue, you can formally specify the inter-parameter dependencies present in the API using *Inter-parameter Dependency Language* (IDL), a DSL designed to support [all types of inter-parameter dependencies found in practice](https://www.researchgate.net/publication/336816181_A_Catalogue_of_Inter-parameter_Dependencies_in_RESTful_Web_APIs). Then, these dependencies will be taken into account when generating test cases.

Following are some examples of dependencies described in IDL. 

## Requires
The presence of a parameter p1 in an API call requires the presence of
another parameter p2, denoted as p1 → p2. 

As an example, in the Paypal Invoicing API, when creating a draft invoice, if the parameter custom.label is present, then custom.custom amount
becomes required, i.e. custom.label → custom.custom amount. Similarly, in
the YouTube Data API, when searching for videos with a certain definition
(parameter videoDefinition), the type parameter must be set to ‘video’, i.e.
videoDefinition → type=video.


## Or

Given a set of parameters p1, p2, . . . , pn, one or more of them must be
included in the API call, denoted as Or(p1, p2, . . . , pn). 

As an example, when setting the information of a photo in the Flickr API,
at least one of the parameters title or description must be provided, i.e.
Or(title, description). Similarly, in the DocuSign eSignature API, at least
one of the parameters from date, envelope ids or transaction ids must be
submitted in the API call when retrieving the status of several envelopes, i.e.
Or(from date, envelope ids, transaction ids).

## OnlyOne

Given a set of parameters p1, p2, . . . , pn, one, and only one of them
must be included in the API call, denoted as OnlyOne(p1, p2, . . . , pn). 

For example, in the Twilio SMS API, when retrieving the messages of a particular account, either the parameter MessagingServiceSid or the parameter
From must be included, but not both at the same time, i.e. OnlyOne(MessagingServiceSid, From). Similarly, when deleting a picture in the PicPlz API, only
one of the parameters id, longurl id or shorturl id must be submitted in the
API call, i.e. OnlyOne(id, longurl id, shorturl id).


## AllOrNone

Given a set of parameters p_1, p_2, . . . , p_n, either all of them are
provided or none of them, denoted as AllOrNone(p1, p2, . . . , pn).

In the GitHub API, for example, the operation to obtain information about
a user accepts two optional parameters, subject type and subject id, and
they must be used together, i.e. AllOrNone(subject type, subject id). In the
payments API Stripe, when creating a Stock Keeping Unit (a specific version of
a product, used to manage the inventory of a store), if inventory.type is set
to ‘finite’, then inventory.quantity must be present, and vice versa, i.e.
AllOrNone(inventory.type=finite, inventory.quantity).

```
IF videoDefinition THEN type=='video';                      // Requires
Or(query, type);                                            // Or
ZeroOrOne(radius, rankby=='distance');                      // ZeroOrOne
AllOrNone(location, radius);                                // AllOrNone
OnlyOne(amount_off, percent_off);                           // OnlyOne
publishedAfter >= publishedBefore;                          // Relational
limit + offset <= 1000;                                     // Arithmetic
IF intent=='browse' THEN OnlyOne(ll AND radius, sw AND ne); // Complex
```

To know more, visit the [IDL repository](https://github.com/isa-group/IDL) and the [sample IDL specifications](https://github.com/isa-group/IDL/tree/master/es.us.isa.interparamdep/resources/expressiveness_evaluation).

# IDL4OAS: including dependencies in an OAS document

You can include the definition of the IDL dependencies within an OAS document using the IDL4OAS extension, like this:

```yaml
  /example/path:
    get:
      parameters:
        - name: "p1"
          in: "query"
          required: false
          type: "boolean"
        - name: "p2"
          in: "query"
          required: false
          type: "string"
      x-dependencies:
        - IF p2=='example string' THEN p1;
        - Or(p1, p2)
      responses:
        default:
          description: "Default"
```