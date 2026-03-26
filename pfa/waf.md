# waf
## Definition :
**web application firewall** protect web application by filtring and monitoring the http between a web application and the internet ,it protect the web application from attacks like **cross-site forgery** , **cross-site-scripting**,**file inclusion** and **sql injection**  

while the proxy protect the client machine , the `waf` is a type of **reverse-proxy** protecting the server from exposure by letting the client pass through the A `WAF` operates through a set of rules often called policies. These policies aim to protect against vulnerabilities in the application by filtering out malicious traffic. The value of a `WAF` comes in part from the speed and ease with which policy modification can be implemented, allowing for faster response to varying attack vectors; during a `DDoS` attack, rate limiting can be quickly implemented by modifying `WAF` policies.

### difference between blocklist and allowlist WAFs
a `waf` based on **blocklist** protect against malicious traffic already known and **allowlist** it only authorize traffic , that have been pre-aproved 

### network-based vs cloud-based vs host-based

**network-based** 
Is usually a hardware implimintation , it cost the most .

**host-based** 
It is integrated in the application costing less than the **network-based** but still consume the server resources of the local application 

**cloud-based** :
The most affortable one ,it offer an easy implimation as easy as changing the `dns` by rediracting traffic , also it can offer a `waf` that is consistently updated to be protectexted against the newest threats. 

the downside of this type is that the security of your application is in the hands of a third party .cloud-based  is one type of cloud firewall


