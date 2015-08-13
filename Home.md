## Roadmap Overview

The following is the official roadmap goals and foundation to what is coming next, the information here will be kept at a very high level, and updated over time as we add/remove features following customers feedback.

Typically there will be a few iterative patch releases between minor and major versions to address any critical issues and bug fixes.

for detailed issue breakdown, please consult the project's [milestones](https://github.com/Mashape/kong/milestones)

### How to Contribute?

The best way to contribute to the roadmap and feature discussions is to discuss with the Mashape Team and Kong Community in realtime through the [Gitter chat channel](https://gitter.im/Mashape/kong) or by simply starting a [new issue](https://github.com/Mashape/kong/wiki/_new) discussion thread.

We collect all requests and ideas and share with the community for feedback, you should watch this space for further roadmap updates as well as the [project issues](https://github.com/Mashape/kong/issues).

## `v0.5` - *August 21, 2015*

There are a number of reported obstacles that are currently limiting faster adoption, primarily around initial setup requirements (Cassandra, Distributions, Configuration) and ease of customization (Guides, Plugins)

The goal is to address those issues through:

###### New Features
- access control lists (ACL)
- response rate limiting (a.k.a Data Usage)
- auth for cassandra
- JTW plugin (merge PR)

###### Architecture
- separate plugins into individual repositories
- determine how to bundle and package final product
- configuration file optimization and detailed documentation

###### Documentation 
- write detailed guides
  - guest posts are welcome
  - illustrate usage of Kong to solve various problem scenarios
- video tutorials

###### Other
- kong aws ami
- kong droplet digitalocean
- release benchmark suite
  - load testing
  - coverage scenarios for every plugin combination

## `v0.6` - *Sept 21, 2015*

With the plugin separation from the Kong Core, faster iteration of individual plugin features and releases will become more feasible, which frees the community to contribute to plugin development separately from the Kong Core, while the Core team can focus on improving the architecture as follows:

###### Architecture
- SQL DAO (PostgreSQL, MySQL, MSSQL, etc ...)
- ability to customize plugin execution priority
- expand plugin scoping options (global, vs. per endpoint, per method, per consumer, etc …)
- cluster awareness

###### Plugins
- load balancing (expose Nginx / Openresty functionality)
- service discovery integration (could be just better guides for use with different products)
- caching control & customization

**Note**: at this point, plugins will be maintained separately from the Core, and would each their own individual milestones and goals within the scope of the plugin logic.