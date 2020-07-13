The aim of this project is to provide a proof of concept as an answer for the following question:

> How to keep a list of URL for internal services synced with the minimal number of manual changes?

Taken as starting point the fact that new services or changes to existing ones requires DNS updates; the best way to keep the corresponding list of URLs is updating it from the place where changes occurs. An automatic way to achieve that is by the use of IaC, updating with only one change the corresponding DNS record and the entry in the list of URLs.

To maintain the list of URLs a service ("bkd" for convenience) should provide an API with at least two main features:
* Obtain a list of registered URLs
* Add a new URL

This project use the following:
* CoreDNS for DNS service,
* Terraform for IaC,
* Go as the language for "bkd" service, and
* MongoDB to store the URL list

What follows is a description of the solution, taken into account how the iteration between Terraform and CoreDNS is modeled and also the semantics for the "bkd" service.

## CoreDNS
> CoreDNS is a DNS server. It is written in Go.

For the current solution a simple setup allowing changes is enough. With the next configuration a zone named "example.com" is provide and the records will be store in a file named "example.db".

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

## Bookmarks Service







