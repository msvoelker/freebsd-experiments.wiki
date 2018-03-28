FreeBSD is able to connect to the internet via DSL. It does this with the _ppp_ program. The following is required for it.

* FreeBSD Host
* DSL Modem
* Internet Service Provider (ISP)

In my configuration I used a FreeBSD 12.0-CURRENT, a Draytek Vigor 130, and Deutsche Telekom as FreeBSD Host, DSL Modem, and ISP, respectively.

![connection](https://github.com/msvoelker/freebsd-experiments/blob/master/dsl/wiki/connection.png)

I configured the modem in bridge mode, such that it only passes through the data. It does not initiate the PPP connection to the ISP. This is the job of FreeBSD. Therefore, it is not necessary to enter the login data from the ISP on the modem.

To let FreeBSD initiate the PPP connection, the _ppp_ program needs to be configured. This is done by the /etc/ppp/ppp.conf configuration file. The content of my ppp.conf file looks like this...