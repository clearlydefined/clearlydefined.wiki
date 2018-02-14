There are relatively few concepts and verbs in ClearlyDefined. Here is a summary of the terms and their meanings:

### Aggregate

### Component
A discrete chunk of open source project output that can be harvested, curated or otherwise defined in ClearlyDefined. For example, an NPM package, GitHub repo, or source archive. Components are more of an input to the system than a element of the system. Users look at the ClearlyDefined definition for a component or request that a component be harvested. Components are identified by coordinates. 

### Coordinates
Coordinates are used to identify various elements in ClearlyDefined. For example, components to harvest, tool outputs, source locations. The coordinates for an entity has at least five parts: type, provider, namespace, name and revision.
* type -- the form of the entity being identified. For example, `git`, `npm`, `sourceArchive`. This is logically, though not actually, equivalent to a mime type.
* provider -- where entity can be found. Examples include `github`, `npmjs`, `mavenCentral`. The system supports a finite set of providers at any given time. 
* namespace -- a qualifier that helps scope the name of the entity being identified. This typically comes from the context of the type. For example, for NPM packages, it is the `scope`, for Maven project it would be the `groupid`, and for GitHub, the `login` (often `org`) is used. If an entity does not have a reasonable namespace, a `-` (hyphen) must be used. That is, the namespace is logically optional but the property must be set.
* name -- the name of the entity. As with `namespace`, the name typically comes from the context of the type. So `artifactid` for Maven, repo `name` for GitHub, etc.
* revision -- the instance of the entity being identified. The exact form of the revision depends on the type and provider. In Git, a commit hash is used. In package managers, the typical package version is used. This value is largely uninterpreted by ClearlyDefined and simply either passed to the provider as needed or used as an opaque string in internal keys.


### Curation

### Curate

### Definition

### Harvest

### Summary

### Summarize

### Tool

### Tool output

