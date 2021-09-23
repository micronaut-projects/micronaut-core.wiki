Reference: [Semantic Versioning](https://semver.org)

##  When does a module upgrade to a patch version? 

- backward compatible backfixes

Applicable labels:

- `type: dependency-upgrade` **only patch dependency upgrades** or minor dependency upgrades for test classpath. 
- `type: doc`
- `type: bug`
- `type: regression`
- `type: improvement`

##  When does a module upgrade to a minor version? 

- Adds functionality in a backwards compatible manner,

Applicable labels:

- `type: dependency-upgrade` **minor dependency upgrades**
- `type: enhancement`

##  When does a module upgrade to a major version? 

- When you make incompatible API changes.

Applicable labels:

- `type: dependency-upgrade` **major dependency upgrades**
- `type: breaking`