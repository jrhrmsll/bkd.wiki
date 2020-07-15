The aim of this project is to provide a proof of concept as an answer for the following question:

> How to keep a list of URL for internal services synced with the minimal number of manual changes?

Taken as starting point the fact that new services or changes to existing ones requires DNS updates; the best way to keep the corresponding list of URLs is updating it from the place where changes occurs. An automatic way to achieve that is by using IaC, updating only time the corresponding DNS record and the list of URLs.

To maintain the list of URLs a service ("bkd" for convenience) should provide an API with at least two main features:
* Obtain a list of registered URLs
* Add a new URL

The solution involve the use of:
* **CoreDNS** for DNS service,
* **Terraform** for IaC,
* **Go** as the language for "bkd" service, and
* **MongoDB** as a database

What follows is a description of the solution, taken into account how the iteration between Terraform and CoreDNS is modeled and also the semantics for the "bkd" service.

## CoreDNS
> CoreDNS is a DNS server. It is written in Go.

For the current solution a simple setup allowing changes is enough. With the next configuration a zone named "example.com" is provided and the records will be store in a file named "example.db".

```
example.com:53 {
    file /root/example.db {
        reload 30s
    }
    log
    errors
    auto
}
```

The meaning of the `reload` directive is described in the corresponding "file" plugin [documentation](https://coredns.io/plugins/file/) as follow:

> reload interval to perform a reload of the zone if the SOA version changes. Default is one minute. Value of 0 means to not scan for changes and reload. For example, 30s checks the zonefile every 30 seconds and reloads the zone when serial changes.

This definition is important, with some implications in the solution design.

Before doing any work with Terraform let see the CoreDNS service in action, running it with docker:

`docker run -it --rm --name coredns -p 53:53/udp -v $(pwd)/coredns:/root/ coredns/coredns:1.7.0 -conf /root/corefile`

`corefile` is the configuration file with the above contents.

The above docker run output something like this:
```
example.com.:53
CoreDNS-1.7.0
linux/amd64, go1.14.4, f59c03d
```
and a query with `dig @localhost bookmarks.example.com` has the following output:

```

; <<>> DiG 9.10.6 <<>> @localhost bookmarks.example.com
; (2 servers found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 36018
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 4096
;; QUESTION SECTION:
;bookmarks.example.com.		IN	A

;; ANSWER SECTION:
bookmarks.example.com.	0	IN	A	10.10.1.5

;; Query time: 5 msec
;; SERVER: ::1#53(::1)
;; WHEN: Mon Jul 13 23:00:22 CEST 2020
;; MSG SIZE  rcvd: 87

```

corresponding to the current entries in the [example.db](https://github.com/jrhrmsll/bkd/blob/master/coredns/example.db) file. It's first line contain the SOA record; changing the version cause the following service output:
```
[INFO] plugin/file: Successfully reloaded zone "example.com." in "/root/example.db" with 2007181250 SOA serial
[INFO] plugin/file: Sent notifies for zone "example.com." to []
```

## Terraform
There are multiple providers for a DNS service in Terraform: "DNS", "DNSimple", etc. and some cloud providers like AWS and GCP bring support through specific resources like "aws_route53_record" and "google_dns_record_set" respectively. Although the "DNS" provider support updates according to RFC 2136, this feature isn't implemented by CoreDNS.

This limitation is solved by a zone file regeneration upon changes and a new SOA's version to force a refresh. Only A records will be considered.

From the Terraform point of view a new record entry has an input similar to:
```
{
      zone      = ".example.com."
      name      = "bookmarks"
      addresses = ["10.10.1.5"]
      tags = {
        team = "devs"
      }
      description = "Bookmarks Service"
},
```
the utility of `tags` and `description` fields will be arise later in relation with Bookmarks service. The above entry is transformed in the following line:
```
bookmarks.example.com. IN A 10.10.1.5
```

and for "real" cases an array of [entries](https://github.com/jrhrmsll/bkd/blob/master/terraform/entries.tf) should be supply.

Without going to deeply, the next fragment is responsible for the zone file:

```
data "template_file" "zone_db_tpl" {
  template = "${file("${path.module}/zone.db.tpl")}"

  vars = {
    version = local.version,
    records = join("\n", local.records)
  }
}

resource "local_file" "zone_db" {
  content  = data.template_file.zone_db_tpl.rendered
  filename = "${path.module}/../coredns/example.db"
}
```

The [zone.db.tpl](https://github.com/jrhrmsll/bkd/blob/master/terraform/zone.db.tpl) template is decorated with the SOA version and a list of A records. Each time `terraform plan` and `terraform apply` are execute, a new `version = formatdate("YYMMhhmmss", timestamp())` is generated and therefore the DNS entries are updated.

Until now what is done covert only the management of CoreDNS. With the entries in place the last step involve some kind of callback to publish changes to the Bookmarks service.

The visual representation is the following:

![](https://github.com/jrhrmsll/bkd/blob/master/terraform/graph.svg)

## Bookmarks Service

This service in it's simple form only need to expose a resource, "bookmarks", allowing a POST request to add a new URL and GET request to obtain a list of them. The payload for a POST request is a JSON object with the following fields:
```
{
   "url": "bookmarks.example.com",
   "tags": {
      "team": "devs"
   },
   "description": "Bookmarks Service"
   "version": "2007181255",
   "mode": "auto"
}
```

The `url` field correspond to the Terraform's "name" for a record entry. The next couple of fields are the same, `version` is the SOA's version and `mode` should be "auto" to differentiate from other sources.

The following Terraform fragment shown how to transform the arrays of DNS entries in the corresponding list of JSON payloads:
```
locals {
...
update_payloads = [
    for entry in local.entries :
    jsonencode({
      version     = local.version
      url        = trimsuffix(join("", [entry.name, entry.zone]), ".")
      description = entry.description
      tags        = entry.tags
      mode        = "auto"
    })
  ]
...
}
```  

## Synchronization
With the Bookmarks service in place is time to explain how to bind it and Terraform. The key here is the `null_resource`, a special resource useful to execute local or remote actions in response to other resource changes, a kind of callback. A property play an important role here,  triggers:
> The triggers argument allows specifying an arbitrary set of values that, when changed, will cause the resource to be replaced.

The following resource declaration contains the glue code:
```
 resource "null_resource" "bookmarks_update" {
  count = length(local.update_payloads)

  triggers = {
    db = local.version
  }

  provisioner "local-exec" {
    command = "curl -d '${local.update_payloads[count.index]}' -H '${local.content_type}' -X POST ${local.bookmarks_service}"
  }
}
```

Without further explanations the POST request is evident, with one request for each record entry. Then whenever the entries change, adding, modifying or removing a record, a service request is done updating the list of URLs.

By the solution nature, a problem arise. Nothing limit the creation of the same URL multiple times. The solution is simple, the version value  increase monotonically; so after updating the URL list, another call to remove all the elements whose version is not equal or is lower is enough to keep synced with the DNS state. The "bookmarks_cleanup" resource take care of this.


## Some considerations
This solution, as a proof of concept has some limitations, but the principles are valid for more real cases. Of course there are other considerations like the communication of changes and the proper tagging of URLs. The means for accessing the service by final users was letting out too. But the most important point is proved, the sync of Bookmarks service from Terraform and the limit of changes to the minimum in only one place.
