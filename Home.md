BYO-NTP is a resource for builders and aspiring builders of Network Time Protocol servers.

The main BYO NTP pages are:

| All Recipes | BYO NTP Recipes | DNS SRV tool |
| ----- | ------ | ------- |
| <a href="https://byo-ntp.github.io"><img src="https://byo-ntp.github.io/img/wiki/all-recipes.png" width="250px"></a> | <a href="https://byo-ntp.github.io/byontp-recipes.html"><img src="https://byo-ntp.github.io/img/wiki/byo-ntp-recipes.png" width="250px"> | <a href="https://byo-ntp.github.io/srv-lookup.html"><img src="https://byo-ntp.github.io/img/wiki/dns-srv-lookup.png" width="250px"></a> |
| A filterable list of every NTP build recipe on the internet | A filterable list of BYO NTP build recipes | DNS SRV lookup tool |

---

## BYO-NTP Resources

- [All Recipes](https://byo-ntp.github.io/) aims to be a complete list of NTP build recipes.
- [BYO-NTP Recipes](https://byo-ntp.github.io/byontp-recipes.html) is a filterable list.
- The [wiki](https://github.com/BYO-NTP/recipes/wiki) has BYO-NTP published NTP build recipes.
- The [tools repo](https://github.com/BYO-NTP/tools) has scripts for deploying and tuning NTP servers as well as measuring and graphing their performance.
- [ntp-offset.sh](https://github.com/BYO-NTP/recipes/wiki/offset)
- [NTP servers via DNS](https://byo-ntp.github.io/srv-lookup.html) tool.

---

## Why?

In April of 2025, I was chatting with a fellow network EngiNerd about NTP servers at his data center. I've run NTP servers for decades, in various environments (home labs, data centers, snowflake servers, etc) and I've always just picked a few good stratum 2 or 3 hosts and carried on. I wondered, how hard is it to hook up a couple GPS devices to existing servers and let them be **better** time servers?

Stratum 1 NTP server operators are chuckling right now–they **know** how deep the rabbit hole goes. Many have forgotten more about NTP than I know. This site is written from the fresh-eyed perspective of someone deep diving into the deep end of NTP time.

I had an abundance of curiosity and time. Add to that a Pi 4, a Pi 5, 2 micro servers, and 2 server-grade servers (older SAS era). I dipped a toe in the water and bought a VK-162 USB GPS mouse. And then a M8Q and M8T. And a 6M and a 7M, and a collection of jumper wires, USB to TTL adapters. serial to TTL adapters, and more!
