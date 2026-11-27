# ELM Topology Strategy

ELM (Engineering Lifecycle Management) is a suite of applications that run on Liberty.

The strategy rests on three principles:

1. Each application has a stable public URL that never changes.
2. A reverse proxy maps these public URLs to wherever the applications actually run.
3. Applications always talk to each other through their public URLs.

## Public URLs

Each application is accessed through a public URL, for example <https://elm.example.com/jts>.

This public URL should not be changed. ELM records it in the repository data (for example in the links between artifacts), so changing it requires a rather complex procedure and adds indirection layers in the repository. See [Changing the public URL by using server rename](https://www.ibm.com/docs/en/engineering-lifecycle-management-suite/lifecycle-management/7.2.0?topic=ci-changing-public-url-engineering-lifecycle-management-applications-by-using-server-rename).

Your deployment should therefore use public URLs like these:

* <https://elm.example.com/jts>
* <https://elm.example.com/ccm>
* <https://elm.example.com/rm>
* <https://elm.example.com/lqe>
* etc.

## Distributing the applications

There is a spectrum of distribution options:

* from one Liberty server hosting all the applications you need (the simplest and cheapest option, but all the applications share the same resources and are restarted together),
* to one Liberty server per machine, each hosting a single application, with as many machines as applications (the best isolation, and each machine can be sized independently, but there are more machines to install, patch and monitor).

If you need flexibility, for example because you may later need to isolate an application on its own machine for performance reasons, add a reverse proxy in front of the Liberty servers. The reverse proxy keeps the public URLs stable and forwards each one to the machine where the application runs. Moving an application to another machine then only changes the reverse proxy configuration, not the URLs. Starting with a reverse proxy even on a single server makes such a move painless later.

In that case, every Liberty server has a private URL (used only by the reverse proxy), and the reverse proxy exposes a public URL. For example (the host names and ports are illustrative):

| Application | Public URL (reverse proxy) | Private URL (Liberty server) |
| ----------- | -------------------------- | ---------------------------- |
| JTS         | `https://elm.example.com/jts` | `https://jts-host:9443/jts` |
| CCM         | `https://elm.example.com/ccm` | `https://ccm-host:9443/ccm` |
| RM          | `https://elm.example.com/rm`  | `https://rm-host:9443/rm`   |

```mermaid
flowchart LR
    Users["Users and clients"] -->|public URLs| Proxy["Reverse proxy<br/>elm.example.com"]
    Proxy -->|private URL| JTS["Liberty: JTS"]
    Proxy -->|private URL| CCM["Liberty: CCM"]
    Proxy -->|private URL| RM["Liberty: RM"]
    JTS -.->|public URL| Proxy
    CCM -.->|public URL| Proxy
    RM -.->|public URL| Proxy
```

Note that applications access each other only through their public URLs, never through the private ones. As the diagram shows, even a call from one application to another goes through the reverse proxy.

That rule does not apply to the databases. Their location is a deployment detail kept in configuration, not part of the public URLs. You can therefore change their connection strings, including the server name. You then only need to update the corresponding configuration file of the ELM application (`teamserver.properties`).

# Cloning in a Pre-production Environment

To test an upgrade, for example, you need a copy of production so that you have meaningful data, such as a significant volume to measure how long the upgrade takes. To do so:

* Copy the set of production machines, including the databases. Take the database copies at the same point in time so that they remain consistent with each other.
* Change the `/etc/hosts` file on every pre-production machine to override the DNS, so that the same URLs as in production keep working. Because applications call each other through their public URLs, the clone must answer to the same names. Otherwise, it would call the production servers.
* Do the same on the client machines you want to test from.

Keep the pre-production environment isolated from production. Do not leave it integrated with production external systems (for example ClearCase or ClearQuest), because test data could then be synchronized into production.
