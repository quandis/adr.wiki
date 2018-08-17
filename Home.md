## Objective

This document is a technical guide integrating attorney system with Freddie ADR system. It describes transmission protocols utilized, xml messaging and schema requirements. It will also outline general usage and common error types.

It is written for both prospective and new system integrators, consultants and other technical professionals interested in integrating with ADR.

## Definitions

The following terms are referred to in this document.

|Term|Definition|
|--|--|
|ADR|Attorney Data Reporting system|
|Endpoint|Web service or HTTP receiver that is exposed by an organization to receive inbound data.|
|QBO|Quandis Business Objects, the platform upon which ADR is configured.|
|ImportForm|Table used to track tasks, formerly known as Milestone in DCS. Aliases include step or event.|
|REST|REpresentational State Transfer|
|HTTPS|Acronym for [Hypertext Transfer Protocol Secure](http://en.wikipedia.org/wiki/HTTP_Secure).|
|[BASIC Authentication](http://tools.ietf.org/html/rfc2617)|HTTP authentication method.|
|Process|A process record in ADR. Process records are database records which represent a Foreclosure, MFR and POC.|
|ImportForm|Table used in ADR for step tracking within an ADR process. Formerly known as Milestone in DCS.|
|DecisionDelay|Table used in ADR to track delays within a process.|
|Message|Table used in ADR to store note or memo data.|
|Ledger|Table used to ADR to store accounting information.|
|ADR Certification|Certification process in which integrators must successfully complete before they are allowed submit data to the ADR production environment.|

## Environments

|Environment|Purpose|Hostname|
|DEV|Development environment used for initial connectivity and integration tests|devadr.quandis.net|
|UAT|QA environment used for system integration testing|integrationadr.quandis.net (to be deprecated as of 08/22/2018)
uatadr.quandis.net|
|PROD|Production environment|integration.freddiemacadr.com (to be deprecated as of 10/04/2018)
www.freddiemacadr.com|

## Authentication 

ADR receives data via the public internet using HTTPS protocol as the standard protocol. VPN connectivity is supported under special circumstances. ADR supports REST service API. ADR uses BASIC Authentication as the primary authentication method. Authentication is obtained by specifying the security credentials configured in the ADR security module.

In order to successfully authenticate with the ADR API, the following HTTP headers must be observed:

|HTTP Header|Additional Notes|
|--|--|
|Authorization|Quandis will procure credentials for each ADR environment. These credentials must be supplied with each call. The credentials are used to construct the BASIC authentication header.|
|User-Agent OR SOAPAction|Ensure HTTP header “User-Agent” is nonexistent in the call or the HTTP header “SOAPAction” exists with a value. By satisfying either, ADR infers the call is an automated request and issues a Basic Authentication challenge instead of redirecting for forms authentication.|

