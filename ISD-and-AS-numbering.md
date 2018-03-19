This page outlines the numbering scheme for SCION ISD and AS numbers. An ISD-AS number is 64-bits, with the top 16 bits indicating the ISD, and the bottom 48 bits indicating the AS.

## ISD numbers
|ISD | Description |
|----|-------------|
| 0 | The wildcard ISD. |
| 1 - 15 | Reserved for documentation and sample code [0]. |
| 16 - 63 | Private Use [1]. They can be used for testing and private deployments. |
| 64 - 4094 | Production ISDs. They should be allocated in ascending order, without gaps and "vanity" numbers. |
| 4095 (2<sup>12</sup>-1) | Reserved. |
| 4096 - 65535 | Reserved. |

## AS numbers
AS numbering is globally unique, and uses a superset of the existing BGP AS numbering scheme [2].

| AS | Description |
|----|-------------|
| 0 | The wildcard AS. |
| 1 - 4294967295 (2<sup>32</sup>-1) | BGP AS numbers [2]. If a BGP AS deploys SCION, it has the same AS number for both BGP and SCION. |
| 4294967296 (2<sup>32</sup>) | Reserved. |
| 4294967297 - 4294967399 | (102 ASes) Reserved for documentation and sample code [0]. |
| 4294967400 - 4299999999 | (roughly 5 million ASes) Reserved for Private Use [1]. They can be used for testing and private deployments. It is recommended to assign private-use AS numbers starting from 4295000000 for easier human consumption. |
| 4300000000 - 281474976710654 (2<sup>48</sup>-2) | SCION-only ASes (i.e. ASes that are created for SCION, and aren’t existing BGP ASes). |
| 281474976710655 (2<sup>48</sup>-1) | Reserved. |

* [0] Analogous to http://www.iana.org/go/rfc5398
* [1] Analogous to http://www.iana.org/go/rfc6996
* [2] https://www.iana.org/assignments/as-numbers/