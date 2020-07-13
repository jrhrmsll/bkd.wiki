The aim of this project is to provide a proof of concept as an answer for the following question:

> How to keep a list of URL for internal services synced with the minimal number of manual changes?

Taken as starting point the fact that new services or changes to existing ones requires DNS updates; the best way to keep the corresponding list of URLs is updating it from the place where changes occurs. An automatic way to achieve that is by the use of IaC, updating with only one change the corresponding DNS record and the entry in the list of URLs.

To maintain the list of URLs a service, -"bkd" for convenience-, should provide an API with at least two main features:
* Obtain a list of registered URLs
* Add a new URL

This project use the following:
* CoreDNS for DNS service,
* Terraform for IaC,
* Go as the language for "bkd" service, and
* MongoDB to store the URL list

What follows is a description of the solution, taken into account how the iteration between Terraform and CoreDNS is modeled and also the semantics for the "bkd" service.

## CoreDNS

## Terraform

## Bookmarks Service







