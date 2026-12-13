<p align="center"><img src="../assets/ida-logo.png" alt="IDA logo" width="180"></p>

# IDA — Identity Driven Architecture

An independent open-source initiative developing embeddable frameworks for identity management, identity governance, network access governance, privileged access governance, declarative business logic and automated provisioning.

## Our approach

- Modular, extensible architecture with clear boundaries.
- Designed as part of a zero-trust architecture: least privilege, explicit authorization and time-limited privileged access. Enforcement remains with the connected target systems.
- Declarative business logic and typed domain models.
- Integration through ports and adapters.
- Embeddable JVM libraries without a mandatory server runtime.
- Open development and permissive licensing.

## Projects

| Repository                                                               | Focus                                                               |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| [open-iam](https://github.com/ida-open/open-iam)                         | Core IAM/IGA framework and Business Logic Framework (BLF)           |
| [open-net](https://github.com/ida-open/open-net)                         | Network access governance framework                                 |
| [open-pam](https://github.com/ida-open/open-pam)                         | Privileged access governance framework                              |
| [open-iam-rule-editor](https://github.com/ida-open/open-iam-rule-editor) | Web-based editor for Open IAM rule packages, processes and policies |
| [open-iam-personio](https://github.com/ida-open/open-iam-personio)       | Personio identity source adapter                                    |
| [open-iam-hrworks](https://github.com/ida-open/open-iam-hrworks)         | HR WORKS identity source adapter                                    |
| [open-iam-loga](https://github.com/ida-open/open-iam-loga)               | P&I LOGA identity source adapter                                    |
| [open-iam-frappehr](https://github.com/ida-open/open-iam-frappehr)       | Frappe HR identity source adapter                                   |
| [open-iam-sage-hr](https://github.com/ida-open/open-iam-sage-hr)         | Sage HR identity source adapter                                     |
| [open-iam-freeipa](https://github.com/ida-open/open-iam-freeipa)         | FreeIPA provisioning target adapter                                 |

## Project status

The projects are in early development and specification stages. Interfaces and architecture may change. The repository descriptions above reflect intended capabilities, not production-ready functionality. Open IAM is not an authentication or SSO provider.

## Contributing

Contributions, design feedback and integration proposals are welcome. Consult the individual repository documentation and contribution guidelines before starting work.

## License

IDA aims to develop permissively licensed open-source software. See each repository's license for applicable terms.
