# IPAC: IndustryPack Driver for EPICS

This is the latest home of the EPICS ipac module, which provides a standard API
for Industry Pack carrier boards, and ensures that drivers for individual IP
modules do not need to understand or control the carrier board they are
installed in. Also included with this software are some IP module drivers that
use the ipac carrier layer.

This web-site gives access to the IPAC source code and its associated
documentation, and provides an issue tracker for reporting bugs and enhancement
requests.


## Hardware Supported

Software is included to control the following hardware:

* [GE Fanuc Embedded Systems](http://www.gefanucembedded.com/) (was GreenSpring, then SBS)
    [VIPC310](http://www.gefanucembedded.com/products/394), [VIPC610](http://www.gefanucembedded.com/products/131),
    [VIPC616](http://www.gefanucembedded.com/products/128), [VIPC626](http://www.gefanucembedded.com/products/480),
    (VIPC618, VIPC627, VIPC628 and VIPC664 may also work) and [ATC40](http://www.gefanucembedded.com/products/263)
    dumb carrier boards
* [TEWS Technologies](http://www.tews.com/) [TVME200](http://www.tews.com/Products/ArticleGroup/TVME/TVME200.html)
    4 slot carrier board (TVME201 and TVME220 should also work)
* [Acromag](http://www.acromag.com/) [AVME-9660](http://www.acromag.com/catalog/414),
    [9668](http://www.acromag.com/catalog/415) and [9670](http://www.acromag.com/catalog/416)
    4 slot carrier boards, which were also sold by Xycom as the XVME-9660 and 9670
* [Hytec Electronics](http://www.hytec-electronics.co.uk/Index.aspx)
    [VICB8002](http://www.hytec-electronics.co.uk/DescriptionPages/DataSheet.aspx?prodID=387) and
    [VICB8004](http://www.hytec-electronics.co.uk/DescriptionPages/DataSheet.aspx?prodID=493) 4 slot carrier boards
* Motorola MVME162 and MVME172 MC680x0 CPU boards with IP slots
* [TEWS Technologies](http://www.tews.com) [Tip810](http://www.tews.com/Products/ArticleGroup/TIP/TIP810.html)
    Basic CANbus interface module

* [GE Fanuc Embedded Systems](http://www.gefanucembedded.com/) (was GreenSpring, then SBS)
    [IP-OCTAL-232 serial interface module](http://www.gefanucembedded.com/products/141)
    (_not_ the newer IP-OctalPlus-232)
* [Acromag](http://www.acromag.com/) [IP520 and IP521 Octal RS232 Serial Communication IP module](https://www.acromag.com/catalog/393/embedded-io-processors/industry-pack-io-products/serial-communication/ip500-series/ip520).

Other module and carrier drivers are also available that use drvIpac, see the
EPICS [Hardware Support Database](http://www.aps.anl.gov/epics/modules/bus.php)
for a list.


## Released Versions

The source code and documentation for each release can be obtained from the
relevent 'IPAC Version' link below:

| IPAC Version | EPICS Base Version |
| ------------ | ------------------ |
| [Version 2.15](../releases/tag/2.15) | 3.14.12 or later |
| [Version 2.14](../releases/tag/2.14) | 3.14.12 or later |
| [Version 2.13](../releases/tag/2.13) | 3.14.9 or later |
| [Version 2.12](../releases/tag/2.12) | 3.14.9 or later |
| [Version 2.11](../releases/tag/2.11) | 3.14.9 or later |
| [Version 2.10](../releases/tag/2.10) | 3.14.9 or later |
| [Version 2.9](../releases/tag/2.9) | 3.14.9 or later |
| [Version 2.8](../releases/tag/2.8) | 3.14.3 through 3.14.8.2 |
| [Version 2.7a](../releases/tag/2.7a) | 3.14.3 through 3.14.8.2 |
| [Version 2.6](../releases/tag/2.6) | 3.14.3 through 3.14.8.2 |
| [Version 2.5](../releases/tag/2.5) | 3.14.2 |
| [Version 2.4](../releases/tag/2.4) | 3.13.x |
| [Version 2.3](../releases/tag/2.3) | 3.13.x |
| [Version 2.2](../releases/tag/2.2) | 3.13.x |
| [Version 2.1](../releases/tag/2.1) | 3.13.x |
| [Version 2.0](../releases/tag/2.0) | 3.13.x |



## License

From version 2.2 of this software onwards, most of the files in the IPAC module
are licensed under the [GNU Lesser General Public License
v2.1](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). If the specific
license concerns you, check the individual source files for information on their
status; all LGPL source files include a statement to that effect in the file
header comments.
