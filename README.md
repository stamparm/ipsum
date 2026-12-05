![Logo](https://i.imgur.com/PyKLAe7.png)

[![License](https://img.shields.io/badge/license-The_Unlicense-red.svg)](https://unlicense.org/)

About
----

**IPsum** is a threat intelligence feed based on 30+ different publicly available [lists](https://github.com/stamparm/maltrail) of suspicious and/or malicious IP addresses, like [IPnoise](https://ipnoise.sekuripy.hr/). All lists are automatically retrieved and parsed on a daily (every 24 hours) basis and the final result is pushed to this repository. The feed contains IP addresses plus an occurrence count (how many source lists each IP appears on). Higher counts generally mean higher confidence and fewer false positives when blocking inbound traffic. Also, list is sorted by occurrence count (highest to lowest).

As an example, to get a fresh and ready-to-deploy auto-ban list of "bad IPs" that appear on at least 3 (black)lists you can run:

```
curl -fsSL https://raw.githubusercontent.com/stamparm/ipsum/master/ipsum.txt 2>/dev/null | grep -v "^#" | grep -Ev '[[:space:]]([12])$' | cut -f 1
```

If you want to try it with `ipset`, you can do the following:

```
sudo -i
apt-get update && apt-get install -y iptables ipset
ipset -q flush ipsum
ipset -q create ipsum hash:ip
for ip in $(curl https://raw.githubusercontent.com/stamparm/ipsum/master/ipsum.txt 2>/dev/null | grep -v "#" | grep -Ev '[[:space:]]([12])$' | cut -f 1); do ipset add ipsum $ip; done
iptables -D INPUT -m set --match-set ipsum src -j DROP 2>/dev/null
iptables -I INPUT -m set --match-set ipsum src -j DROP
```

In directory [levels](levels) you can find preprocessed raw IP lists based on number of blacklist occurrences (e.g. [levels/3.txt](levels/3.txt) holds IP addresses that can be found on 3 or more blacklists).

Wall of Shame (2026-12-05)
----

|IP|DNS lookup|Number of (black)lists|
|---|---|--:|
193.47.62.152|-|11
193.47.62.153|-|11
2.57.122.166|-|10
138.226.239.233|-|10
138.226.239.234|-|10
193.47.62.149|-|10
2.57.122.165|-|9
62.60.130.148|-|9
93.123.109.181|-|9
2.57.122.164|-|8
71.6.146.186|inspire.census.shodan.io|8
80.94.92.142|-|8
80.94.95.115|-|8
102.220.45.186|-|8
103.248.120.6|-|8
119.204.122.94|-|8
167.94.146.57|57.146.94.167.censys-scanner.com|8
193.46.255.86|-|8
193.47.62.147|-|8
193.47.62.148|-|8
195.178.110.78|-|8
209.99.190.186|-|8
2.57.121.25|hosting25.tronicsat.com|7
2.57.121.112|dns112.personaliseplus.com|7
2.57.122.168|-|7
2.57.122.209|-|7
3.130.168.2|scan.visionheight.com|7
18.116.101.220|scan.visionheight.com|7
18.218.118.203|scan.visionheight.com|7
34.142.110.144|144.110.142.34.bc.googleusercontent.com|7
35.206.139.159|159.139.206.35.bc.googleusercontent.com|7
35.206.153.241|241.153.206.35.bc.googleusercontent.com|7
35.206.172.81|81.172.206.35.bc.googleusercontent.com|7
35.210.7.114|114.7.210.35.bc.googleusercontent.com|7
35.210.62.153|153.62.210.35.bc.googleusercontent.com|7
35.210.71.149|149.71.210.35.bc.googleusercontent.com|7
35.210.89.32|32.89.210.35.bc.googleusercontent.com|7
35.210.125.227|227.125.210.35.bc.googleusercontent.com|7
35.210.174.30|30.174.210.35.bc.googleusercontent.com|7
35.210.238.150|150.238.210.35.bc.googleusercontent.com|7
45.138.12.47|-|7
61.76.38.54|-|7
62.60.130.219|-|7
64.62.197.2|-|7
64.62.197.122|-|7
64.62.197.137|-|7
64.62.197.152|-|7
66.132.172.100|100.172.132.66.censys-scanner.com|7
66.132.172.111|111.172.132.66.censys-scanner.com|7
66.132.172.131|131.172.132.66.censys-scanner.com|7
66.132.172.143|143.172.132.66.censys-scanner.com|7
66.132.172.177|177.172.132.66.censys-scanner.com|7
66.132.172.215|215.172.132.66.censys-scanner.com|7
66.132.172.221|221.172.132.66.censys-scanner.com|7
66.132.195.52|52.195.132.66.censys-scanner.com|7
66.132.195.85|85.195.132.66.censys-scanner.com|7
66.132.195.100|100.195.132.66.censys-scanner.com|7
66.132.224.91|91.224.132.66.censys-scanner.com|7
66.132.224.224|224.224.132.66.censys-scanner.com|7
66.132.224.238|238.224.132.66.censys-scanner.com|7
69.5.169.22|69-5-169-22.infrawat.ch|7
69.5.169.27|69-5-169-27.infrawat.ch|7
69.5.169.245|69-5-169-245.infrawat.ch|7
71.6.146.130|refrigerator.census.shodan.io|7
74.225.156.91|-|7
77.239.124.38|-|7
77.239.124.71|-|7
77.239.124.74|-|7
78.128.112.74|ip-112-74.4vendeta.com|7
79.72.59.54|-|7
80.82.77.33|sky.census.shodan.io|7
80.94.95.116|-|7
86.54.31.34|wine.census.shodan.io|7
92.207.4.157|-|7
93.123.109.119|-|7
98.157.226.99|syn-098-157-226-099.res.spectrum.com|7
103.25.47.94|rainbowisp.in|7
103.70.40.36|-|7
103.98.152.181|-|7
133.88.107.91|v133-88-107-91.lkwq.static.cnode.jp|7
138.68.7.3|ecb5804a.scanners.onlyscans.net|7
141.98.10.199|prqn.talonted.eu.com|7
147.185.132.27|-|7
147.185.132.70|-|7
151.243.11.42|-|7
151.243.11.43|-|7
151.243.11.45|-|7
151.243.11.104|-|7
151.243.11.107|-|7
151.243.11.132|-|7
151.243.11.135|-|7
151.243.11.143|-|7
151.243.11.179|-|7
152.32.182.8|-|7
167.94.146.49|49.146.94.167.censys-scanner.com|7
167.94.146.58|58.146.94.167.censys-scanner.com|7
167.94.146.59|59.146.94.167.censys-scanner.com|7
193.24.211.213|-|7
193.47.62.69|-|7
193.187.110.158|-|7
195.178.110.227|-|7
195.178.110.228|-|7
195.178.110.232|-|7
196.188.93.169|-|7
207.241.172.229|ip-207-241-172-229.my-advin.com|7
209.99.190.215|-|7
219.63.3.61|softbank219063003061.bbtec.net|7
220.247.224.226|-|7
