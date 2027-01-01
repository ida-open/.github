<p align="center"><img src="../assets/ida-logo.png" alt="IDA logo" width="180"></p>

# IDA — Identity Driven Architecture

An independent open-source initiative developing embeddable frameworks for identity management, identity governance, network access governance, privileged access governance, policy enforcement, declarative business logic and automated provisioning.

## Our approach

- Modular, extensible architecture with clear boundaries.
- Designed as part of a zero-trust architecture: least privilege, explicit authorization and time-limited privileged access. Enforcement remains with the connected target systems; for applications and APIs, Open PEP is designed as the enforcement point.
- Declarative business logic and typed domain models.
- Integration through ports and adapters.
- Embeddable JVM libraries without a mandatory server runtime.
- Open development and permissive licensing.

## Projects

### Reference and compliance

| Repository                                                                       | Focus                                                                         |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| [ida-zero-trust-reference](https://github.com/ida-open/ida-zero-trust-reference) | Reference application combining Open IAM, Open NET and Open PAM               |
| [ida-compliance](https://github.com/ida-open/ida-compliance)                     | EU cybersecurity gap analysis, Zero Trust documentation and evidence tracking |

### Frameworks

| Repository                                       | Focus                                                     |
| ------------------------------------------------ | --------------------------------------------------------- |
| [open-iam](https://github.com/ida-open/open-iam) | Core IAM/IGA framework and Business Logic Framework (BLF) |
| [open-net](https://github.com/ida-open/open-net) | Network access governance framework                       |
| [open-pam](https://github.com/ida-open/open-pam) | Privileged access governance framework                    |
| [open-pep](https://github.com/ida-open/open-pep) | Policy enforcement framework for applications and APIs    |

### Tooling

| Repository                                                               | Focus                                                               |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| [open-iam-rule-editor](https://github.com/ida-open/open-iam-rule-editor) | Web-based editor for Open IAM rule packages, processes and policies |

### Open IAM adapters

| Repository                                                           | Focus                         |
| -------------------------------------------------------------------- | ----------------------------- |
| [open-iam-personio](https://github.com/ida-open/open-iam-personio)   | Personio identity source      |
| [open-iam-hrworks](https://github.com/ida-open/open-iam-hrworks)     | HR WORKS identity source      |
| [open-iam-loga](https://github.com/ida-open/open-iam-loga)           | P&I LOGA identity source      |
| [open-iam-frappehr](https://github.com/ida-open/open-iam-frappehr)   | Frappe HR identity source     |
| [open-iam-sage-hr](https://github.com/ida-open/open-iam-sage-hr)     | Sage HR identity source       |
| [open-iam-freeipa](https://github.com/ida-open/open-iam-freeipa)     | FreeIPA provisioning target   |
| [open-iam-auth0](https://github.com/ida-open/open-iam-auth0)         | Auth0 provisioning target     |
| [open-iam-authentik](https://github.com/ida-open/open-iam-authentik) | Authentik provisioning target |
| [open-iam-zitadel](https://github.com/ida-open/open-iam-zitadel)     | Zitadel provisioning target   |
| [open-iam-home-assistant](https://github.com/ida-open/open-iam-home-assistant) | Home Assistant provisioning target for user accounts and group memberships |
| [open-iam-janssen](https://github.com/ida-open/open-iam-janssen) | Janssen Server provisioning target for SCIM extension attributes, ownership markers and Janssen-specific update behavior |

### Open NET adapters

| Repository                                                         | Focus                       |
| ------------------------------------------------------------------ | --------------------------- |
| [open-net-ovn](https://github.com/ida-open/open-net-ovn)           | OVN network target          |
| [open-net-ovs](https://github.com/ida-open/open-net-ovs)           | Open vSwitch network target |
| [open-net-nftables](https://github.com/ida-open/open-net-nftables) | nftables firewall target    |
| [open-net-srlinux](https://github.com/ida-open/open-net-srlinux)   | SR Linux network target     |
| [open-net-k8s](https://github.com/ida-open/open-net-k8s)           | Kubernetes network target   |

### Open PAM adapters

| Repository                                                             | Focus                             |
| ---------------------------------------------------------------------- | --------------------------------- |
| [open-pam-postgresql](https://github.com/ida-open/open-pam-postgresql) | PostgreSQL privilege target       |
| [open-pam-vault](https://github.com/ida-open/open-pam-vault)           | HashiCorp Vault credential target |
| [open-pam-teleport](https://github.com/ida-open/open-pam-teleport)     | Teleport session target           |

## Project status

Open IAM is in development and has no release yet. Its repository includes a PostgreSQL persistence
adapter and a runnable reference application with a Keycloak provisioning scenario. Sign-in and single sign-on
are handled by an external identity provider.

Open PEP is in early development and has no usable function yet. Its requirements specification has been accepted.

Open NET and Open PAM have draft requirements, architecture views and partial technical specifications. Their listed
target adapters and the IDA Zero Trust Reference have draft requirements.
The Open IAM adapters for Auth0, Authentik, Zitadel, Home Assistant and Janssen Server also have draft requirements.
The rule editor, the five HR source adapters and the FreeIPA target adapter have technical specifications.
Interfaces and architecture may change.

## Contributing

Contributions, design feedback and integration proposals are welcome. Consult the individual repository documentation and contribution guidelines before starting work.

## License

IDA aims to develop permissively licensed open-source software. See each repository's license for applicable terms.
