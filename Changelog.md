# Caravan 0.2

## Baking

- Update versions to Vault (1.9.0), Consul (1.10.4), Nomad (1.2.2)
- Ansible and initial multi OS support
- Allow to disable Nomad installation
- Bintray shutdown migration

## Infra AWS

- Persistence volumes
- Plugable Nomad
- Network architecture refactor [Diagram](https://lucid.app/publicSegments/view/82496ccf-b453-48c6-81df-230784870538/image.png)
- Let's encrypt CA fixes

## Infra GCP

- Persistence volumes
- Optional monitoring node
- Let's encrypt CA fixes

## Infra Azure

- Persistence volumes
- Optional monitoring node
- Let's encrypt CA fixes

## Platform

- Plugable Nomad
- Consul encryption

## Application Support

- Envoy Jaeger tracing upgrade
- Native Consul terminating gateway
- Optional nomad jenkins volume

# Caravan 0.1

- First public beta release 🎉
- Fully automated deployment of Vault, Consul, Nomad and some goodies
- Support for AWS, Azure and GCP
- Support for HashiCorp Enterprise products