# github-runners

balena deployment of self-hosted GitHub runners

Runners are deployed in two variants, `vm` and `container`, where `vm` is
isolated and safe to use on public repositories.

See [github-runner-vm](https://github.com/product-os/github-runner-vm) and
[self-hosted-runners](https://github.com/product-os/self-hosted-runners) for
image sources.

## Environment Variables

See `docker-compose.yml` for environment variables used by the runner services.

## VM Runner Sizes

Firecracker allows overprovisioning or oversubscribing of both CPU and memory
resources for virtual machines (VMs) running on a host. This means that the
total vCPUs and memory allocated to the VMs can exceed the actual physical CPU
cores and memory available on the host machine.

In order to make the most efficient use of host resources, we want to slightly
underprovision the host hardware so if/when all allocated resources are consumed
by jobs (e.g. yocto) there should be no overlap that could lead to performance
degradation.

See the [github-runner-vm](https://github.com/product-os/github-runner-vm)
README for more.

## Provision New Hardware

The provisioning procedures in Fibery are the source of truth:

- [Hetzner](https://balena.fibery.io/Security/Information_Security_and_Reliability_Procedure/315)
- [Leaseweb](https://balena.fibery.io/Security/Information_Security_and_Reliability_Procedure/314)

Pass the target runner fleet to `balena os configure -f`:

- x64: <https://dashboard.balena-cloud.com/fleets/2123949>
- ARM64: <https://dashboard.balena-cloud.com/fleets/2123948>
