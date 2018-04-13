This page outlines the numbering scheme for SCION ISD and AS numbers. An ISD-AS number is 64-bits, with the top 16 bits indicating the ISD, and the bottom 48 bits indicating the AS. The text representation uses a `-`-separator between the ISD and AS numbers. E.g. `4-0:1:f`.

## ISD numbers
### Formatting
ISD numbers are formatted as decimal.
### Allocations
|ISD | Description |
|----|-------------|
| 0 | The wildcard ISD. |
| 1 - 15 | Reserved for documentation and sample code [0]. |
| 16 - 63 | Private Use [1]. They can be used for testing and private deployments. |
| 64 - 4094 | Production ISDs. They should be allocated in ascending order, without gaps and "vanity" numbers. |
| 4095 (2<sup>12</sup>-1) | Reserved. |
| 4096 - 65535 | Reserved. |

## AS numbers
AS numbering is globally unique, and uses a super-set of the existing BGP AS numbering scheme [2].

### Formatting
The default formatting for AS numbers is very similar to IPv6 ([summary](https://en.wikipedia.org/wiki/IPv6_address#Recommended_representation_as_text), [RFC 5952](https://tools.ietf.org/html/rfc5952)). It uses a 16-bit `:`-separated lower-case hex encoding with leading 0's ommitted: `0:0:0` to `ffff:ffff:ffff`. 

**N.b.** that the `::` zero-compression feature of IPv6 is _not_ legal. It has very limited use in a 48-bit address space, and would just add an extra complication for very little gain.

As `:` isn't a legal filename character on both windows and mac platforms, a file/directory name that contains an AS number should use `_` as a separator instead. E.g. a dir for `1-11:bc:1c` could be `ISD1-AS11_bc_1c`.

In order to provide easy comparison with BGP AS numbers, any AS number in the BGP AS range (1 - 2<sup>32</sup>-1) is represented as _decimal_. While it is legal to write a BGP AS number using the SCION AS syntax, programs should always use the decimal representation for display. E.g. if a program receives `0:1:f` it would display it as `65551`.

### Allocations
| AS | Description |
|----|-------------|
| 0 | The wildcard AS. |
| 1 - 4_294_967_295 (2<sup>32</sup>-1) | BGP AS numbers [2]. If a BGP AS deploys SCION, it has the same AS number for both BGP and SCION. |
| 4_294_967_296 (2<sup>32</sup>) | Reserved. |
| 4_294_967_297 - 4_294_967_399 | (102 ASes) Reserved for documentation and sample code [0]. |
| 4_294_967_400 - 4_299_999_999 | (roughly 5 million ASes) Reserved for Private Use [1]. They can be used for testing and private deployments. It is recommended to assign private-use AS numbers starting from 4_295_000_000 for easier human consumption. |
| 4_300_000_000 - 281_474_976_710_654 (2<sup>48</sup>-2) | SCION-only ASes (i.e. ASes that are created for SCION, and aren’t existing BGP ASes). |
| 281_474_976_710_655 (2<sup>48</sup>-1) | Reserved. |

* [0] Analogous to http://www.iana.org/go/rfc5398
* [1] Analogous to http://www.iana.org/go/rfc6996
* [2] https://www.iana.org/assignments/as-numbers/