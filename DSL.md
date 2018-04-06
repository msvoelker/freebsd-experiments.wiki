FreeBSD is able to connect to the internet via DSL. It does this with the _ppp_ program. The following is required for this.

* FreeBSD Host
* DSL Modem
* Internet Service Provider (ISP)

In my configuration I used a FreeBSD 12.0-CURRENT, a Draytek Vigor 130, and Deutsche Telekom as FreeBSD Host, DSL Modem, and ISP, respectively.

[[/dsl/connection.png|connection]]

I configured the modem in bridge mode, such that it only passes through the data. It does not initiate the PPP connection to the ISP. This is the job of FreeBSD. Therefore, it is not necessary to enter login data from the ISP on the modem.

## _ppp_ configuration

To let FreeBSD initiate the PPP connection, the _ppp_ program needs to be configured. This is done by the /etc/ppp/ppp.conf configuration file. The content of my ppp.conf file looks like this.

```
default:
  set log Phase tun command ipcp ipv6cp # you can add more detailed logging if you wish
  set ifaddr 10.0.0.1/0 10.0.0.2/0

vdsl:
  set device PPPoE:igb2
  set authname XXX
  set authkey XXX
  set MTU 1492
  set MRU 1492
  set dial
  set login
  set echoperiod 30
  add default HISADDR
  add default HISADDR6
  disable lqr           # telekom rejects it
  disable acfcomp       # telekom rejects it
  enable echo
  shell ifconfig tun0 inet6 accept_rtadv
```

`set ifaddr 10.0.0.1/0 10.0.0.2/0` - this configures ppp to use 10.0.0.1 as local and 10.0.0.2 as peer address. These are dummy addresses. During negotiation, the ISP will tell the FreeBSD Host which IP address it has to use.

`set device PPPoE:igb2` - this configures _ppp_ to initiate a PPPoE connection via the ethernet interface igb2.

The XXX after `set authname` and `set authkey` needs to be replaced with the actual username and password you got from your ISP.

`enable echo` - this configures _ppp_ to periodically send echo requests to the ISP router. I recommend to enable it, because otherwise FreeBSD will not notice if the ISP router lost the PPP connection.

`shell ifconfig tun0 inet6 accept_rtadv` - this configures _ppp_ to execute a shell command that accepts IPv6 router advertisements on tun0 interface in order to use IPv6 Stateless Autoconfiguration.

To let _ppp_ automatically initiate a connection after FreeBSD has started, some more configuration in /etc/rc.conf is needed. My rc.conf contains the following lines.

```
ipv6_enable="YES"
ipv6_network_interfaces="tun0 lo0"

ppp_enable="YES"
ppp_mode="ddial"
ppp_nat="YES"
ppp_profile="vdsl"
```

`ipv6_enable="YES"` - enables IPv6 ...

`ipv6_network_interfaces="tun0 lo0"` - ... on interfaces tun0 and lo0.

`ppp_profile="vdsl"` - configures _ppp_ to use the _vdsl_ profile (specified in /etc/ppp/ppp.conf).

With this configuration, _ppp_ creates the tunnel interface tun0 and connects to the router of my ISP. After that, FreeBSD is connected to the internet and `ifconfig` shows the following.

```
tun0: flags=8051<UP,POINTOPOINT,RUNNING,MULTICAST> metric 0 mtu 1492
	options=80000<LINKSTATE>
	inet6 _MY_IPv6_ADDR_ prefixlen 64 autoconf 
	inet6 fe80::20d:b9ff:fe42:7638%tun0 prefixlen 64 scopeid 0x5 
	inet _MY_IPv4_ADDR_ --> 217.0.117.227  netmask 0xffffffff 
	nd6 options=23<PERFORMNUD,ACCEPT_RTADV,AUTO_LINKLOCAL>
	groups: tun 
	Opened by PID 473
```

## Purpose of tunnel interface

_ppp_ creates a tunnel interface tun0 to hide the PPP complexity. tun0 can be used as a regular IP interface. However, if FreeBSD sends a packet to tun0, it adds the PPP layer and then forwards it via igb2 (which is my physical interface) towards the ISP router.

[[/dsl/tunnel.png|tunnel]]

## PPP packet flow

In order to open a PPP connection, some parameters need to be negotiated. It starts with the PPP over Ethernet Discovery protocol (PPPoED). FreeBSD broadcasts a Active Discovery Initiation via igb2 to find a PPP partner. If the ISPs router is in the right mood, it replies with an Active Discovery Offer. The following diagram shows the PPPoED packet flow.

[[/dsl/packet flow - pppoed.png|pppoed]]

Now, after the PPP partners have found each other, the negotiation starts. It starts with the PPP Link Control Protocol (LCP). FreeBSD and the ISP router both send a Configuration Request. In this request the peers list the features they like to use. If the other site accepts all features, it replies with a Configuration Ack. After that, my FreeBSD periodically sends every 30 seconds an Echo Request. If the PPP connection on the ISP router is still active, the router replies with an Echo Reply. The following diagram shows the PPP LCP packet flow.

[[/dsl/packet flow - ppp lcp.png|lcp]]

The general PPP features are now negotiated. The next steps are authentication via Password Authentication Protocol (PAP) and the negotiation of specific parameters for each upper layer protocol. In my configuration these protocols are IPv4 (via IPCP) and IPv6 (via IPV6CP). FreeBSD also tries to use CCP, but my ISP rejects this protocol. Among other things the following diagram shows how the IPv4 addresses are negotiated.

[[/dsl/packet flow - ppp.png|ppp]]

That's it. Now, the PPP connection is up and running. In my case, this means my FreeBSD machine is online. If, one day, I shut down the FreeBSD machine, the PPP connection will be closed. For this, FreeBSD sends a Terminate Request for each used control protocol (IPCP, IPV6CP, and LCP).

[[/dsl/packet flow - ppp terminate.png|terminate]]