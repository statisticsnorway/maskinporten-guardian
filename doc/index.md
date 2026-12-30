# Maskinporten Guardian

<img align="left" src="img/guardian-120x204.png">

Maskinporten Guardian allows SSB services and trusted users to retrieve
[Maskinporten](https://samarbeid.digdir.no/maskinporten/dette-er-maskinporten/96) access tokens.

> TLDR: Maskinporten Guardian exchanges keycloak access tokens for Maskinporten access tokens.

The Guardian manages sensitive information such as certificates and secrets. It keeps track of who can retrieve access
tokens on behalf of different _Maskinporten clients_. The Guardian also handles audit logging, making it easy to see
_who_ requested access to _what_ API _when_.

## Client libraries

Use a client library instead of calling the Guardian directly:

| Language | Library |
|---|---|
| Java | [guardian-client-java](https://github.com/statisticsnorway/guardian-client-java) |
| Python | [ssb-guardian-client](https://github.com/statisticsnorway/ssb-guardian-client) |

## What's Maskinporten?

Maskinporten is a national, common solution providing secure authentication and access control that enables data
exchange between different Norwegian data providers. A [growing number](https://samarbeid.digdir.no/maskinporten/maskinporten/995)
of APIs are being protected by Maskinporten.

Access to Maskinporten is administered via _[Samarbeidsportalen](https://samarbeid.digdir.no/)_. Organizations (e.g., SSB) that need to consume an
API protected by Maskinporten will create a _maskinporten client_ in this administrative portal. The _maskinporten
clients_ are configured to be trusted with a set of possible "data scopes" for which the client can retrieve data. It
is a prerequisite that an agreement between the data-consuming organization (e.g., SSB) and the data-providing
organizations (e.g., Skatteetaten) must be established in advance.

## How can I get access?

> ~~None shall pass!~~ Only trustworthy ones shall pass!

<img align="right" width="200" src="img/bridge-keeper-558x336.png">

So, you want to become a trusted party? You will need to:

1. Get hold of a Maskinporten client ID associated with the API(s) that you want to consume. Administrators of
   _[Samarbeidsportalen](https://samarbeid.digdir.no/)_ can help you with this. If in doubt, post a question on the
   #hjelp_dapla Slack channel.
2. Obtain information about the Maskinporten _data scopes_ for the API you are consuming. The API provider should be able to supply this.
3. The default and preferred way to access Maskinporten Guardian is via so-called _M2M Users_ (Machine-to-machine).
4. These users are associated with applications - not persons. Ask _Team Statistikktjenester_ to help you create a
   _Keycloak M2M User account_ associated with your Maskinporten client ID. They will give you a Keycloak M2M user ID and password
   that can later be used to retrieve an M2M Keycloak token.

    It is possible to access Maskinporten Guardian via your personal user account (using personal keycloak token) as
    well. In this case you will need to ask _Team Statistikktjenester_ to configure Maskinporten Guardian to trust your user account for
    the Maskinporten client ID.

5. With your Keycloak token (either M2M or personal) you will be able to query Maskinporten Guardian for
   a Maskinporten access token. Then, use the Maskinporten access token to query the Maskinporten-protected API.

## Examples

The [Postman collection](examples/postman/README.md) demonstrates how you...

* as an _M2M user_ can get hold of a keycloak access token
* as an _M2M user_ can get hold of a maskinporten access token
* as a _personal user_ can get hold of a maskinporten access token

There is also a [Python example](https://github.com/statisticsnorway/maskinporten-guardian/blob/master/doc/examples/python/client.py).

Also, be sure to check out [Dapla Docs](https://docs.dapla.ssb.no/dapla-developer/auth-tokens) for complementary
documentation on how you can get hold of access tokens.

## How does Maskinporten Guardian work

![Overview](img/maskinporten-guardian-overview.png)

## References

* <https://docs.digdir.no/maskinporten_overordnet.html>
* <https://github.com/ks-no/fiks-maskinporten>
* Development, build and release: see the [README](https://github.com/statisticsnorway/maskinporten-guardian#development)
