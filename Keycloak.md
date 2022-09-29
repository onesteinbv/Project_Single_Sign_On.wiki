# Information specific to the installation of Keycloak

Keycloak is used as the main identoity provider for this project.

So it does not do SSO itself, as it is the identity provider (Idp) and not the application, aka service provider (SP).

A fresh Keycloak installation allows the first user to set its admin userid and password.
Since it does this in the localhost interface only, and we deploy on servers where we can not access the localhost interface remotely, and
we do not like to install a graphic environment with browser on the server we use a different method.

When started for the first time it is possible to set userid and password on the command line (and with environment variables, if you like).

This is the way we provision the Keycloak server with admin id and password.

You will need this password every time you want to manage users or create realms in Keycloak.

It would be a smart idea to read up a bit about how this SSO stuff actually works.

Also, the browser extension "saml-tracer" has proven to be extremely valuable at some times.

- [What is an Entity ID](https://spaces.at.internet2.edu/display/federation/saml-metadata-entityid)

