XDI2 **release 0.7 ("Belgrade")** is the release currently under development.

Release Notes: https://github.com/projectdanube/xdi2/blob/master/RELEASENOTES

Issues: https://github.com/projectdanube/xdi2/issues?q=is%3Aopen+is%3Aissue+milestone%3Arelease-0.7

## Information

### XDI shifts and features:

- Execute the [No Value Node Shift](https://github.com/projectdanube/xdi2-tools/wiki/No-Value-Node-Shift). ([no-value-node](https://github.com/projectdanube/xdi2/wiki/no-value-node) branch)
- Execute the [Star Shift](https://github.com/projectdanube/xdi2-tools/wiki/Star-Shift). ([star-shift](https://github.com/projectdanube/xdi2/wiki/star-shift) branch)
- Re-introduce the $add and $mod operations, to be able to append and modify data. ([add-mod](https://github.com/projectdanube/xdi2/wiki/add-mod) branch)
- Enable true "response messages" that have the same features as their corresponding "request messages". This is important for "deferred requests" in XDI Connect (see below). ([async-messages](https://github.com/projectdanube/xdi2/wiki/async-messages) branch)
- Support for data usage policies in link contracts.
- Support for a publish/subscribe mechanism in link contracts using $push.

### Link contract establishment:

- Continue work on connection requests/invitations, which are currently at an experimental stage.
- Support for "deferred" connection requests/invitations. This refers to scenarios when connection requests/invitations cannot be approved automatically and need user interaction (e.g. via cloud manager).
- Support for unhosted applications to issue connection requests/invitations.
- Support for mobile applications to issue connection requests/invitations.
- Improvements to the authorization service, to better display the details of connection requests/invitations.
- Improvements to the actual link contract instantiation process.
- Add tools to the cloud manager application for creating link contract templates and connection requests/invitations.

### Performance:

- Consider mapping of XDI graph to DB records, and mapping of XDI operations to DB operations.
- Possibly choose an alternative graph store other than MongoDB, Redis.
- Consider cache and load balancing for graph store layer.
- Optimize Network I/O, link contract evaluation, crypto primitives, and other computationally intensive tasks.
- Consider DoS attacks.

### Security:

- Instead of storing private keys in graphs, consider a better abstraction layer for crypto primitives.
- TODO: Consider more security topics that need work

### Demo and example development:

- Minor updates to the existing Acmenews demo, which shows how an individual can log in to a website. This involves a connection request between a business and an individual.
- Minor updates to the existing Acmepizza demo, which shows how an individual can allow a website to access their e-mail address. This involves a connection request between a business and an individual.
- Minor work on the existing Cloud Card demo, which shows access to "public" and "private" parts of an individual's cloud card. This involves a connection invitation between individuals.
- Minor work on the existing XDI Ninja! browser plugin for "following" people's attributes.
- Develop a demo to show capabilities of XDI2 connectors, e.g. Facebook connector.
- Develop a demo that shows how to send text messages between clouds. This scenario was discussed during a "virtual XDI2 hackathon" in October.
- Develop a TBD demo that shows how an unhosted browser application can issue a connection request/invitations.
- Develop a TBD demo that shows how a mobile application can issue a connection request/invitation.
- For each one of the above demos: Create a screencast, and a technical description of the flow.
