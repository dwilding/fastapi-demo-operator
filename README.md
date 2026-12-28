This is a small [Juju charm](https://canonical.com/juju/charms-architecture) based on [From zero to hero: Write your first Kubernetes charm](https://canonical.com/juju/docs/ops/latest/tutorial/from-zero-to-hero-write-your-first-kubernetes-charm/). The charm requires a PostgreSQL database and supports observability apps from the COS Lite bundle.

The charm's integration tests extend the *zero to hero* charm:

- There's an extra test that exercises the workload over HTTP.
- There are extra tests that integrate the charm with Prometheus and Grafana (the *zero to hero* charm already tests the Loki integration).
- The tests use [jubilant-prewire](https://github.com/dwilding/jubilant-prewire) to guard against slow image pulls.

The charm's CI workflows are based on [How to set up continuous integration for a charm](https://canonical.com/juju/docs/ops/latest/howto/set-up-continuous-integration-for-a-charm/), with extra workflows:

- [charmlint.yaml](.github/workflows/charmlint.yaml) uses [charmlint](https://canonical.com/juju/docs/charmlint/) to check the charm against Canonical's best practices.
- [jjx.yaml](.github/workflows/jjx.yaml) uses [jjx](https://github.com/dwilding/jjx) to simulate the charm's integration tests, which runs in a fraction of the time of the real Juju integration tests.
