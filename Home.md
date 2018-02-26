# So, what’s ClearlyDefined?

We're on a mission to help FOSS projects thrive by being, well, clearly defined. Lack of clarity around licenses and security vulnerabilities reduces engagement -- that means fewer users, fewer contributors and a smaller community. This is a community-wide challenge and we're taking a community-wide approach. We want to:

* Raise awareness within FOSS project teams
* Make it easy to identify and supply missing information
* Automatically harvest data from projects
* Crowd-source the curation that data
* Feed the curation work back to the original projects

Large-scale FOSS consumers often struggle to fully gather basic things like the license for a component, the source location (e.g., Git commit) for a version, details to be included in attributions (e.g, copyright holders in a Notices file). The net result is that projects lacking clarity on these points regularly face significant friction in the FOSS consumers’ internal processes ultimately affecting project engagement. Everyone loses.
    
To date, most people are paying vendors for tools incurring expenses to vet FOSS either through repetitive, duplicative efforts or through employing external services to do this task. ClearlyDefined seeks to help FOSS projects be more clear from the beginning. It provides a mechanism for harvesting available data using tools like ScanCode, Fossology, and others, at scale and facilitates crowd-sourcing the curation of that information when ambiguities or gaps arise in the metadata. The ultimate goal of harvesting and curation is to contribute any new-found clarity (e.g, new licenses found) to the upstream projects so they can include that info in their next release -- thus becoming more clearly defined. Everyone wins.

You might be able to participate in this effort in several different ways. Here are the things we are currently thinking about:

* Code/infrastructure: Running harvesters requires some code and infrastructure. There's a backend service that does the work and surfaces the data in an API, facilities for curating (via GitHub pull requests), and a website that gives users access. This all runs on hardware somewhere and is managed/driving by a set of people.

* Curators: If you are a large FOSS consumer, you may have people who currently spend time gathering this info for the FOSS you use. ClearlyDefined gives those folks a venue for doing that work in an open and collaborative way. We intend to openly share practices and results. Given the factual nature of the data at hand, there is relatively little opinion or risk involved. Curators are also involved in driving discoveries upstream and engaging with project teams.

* Data: Assuming you have been doing this work already, you have spent countless hours gathering the relevant data for components you're using. You can contribute that data directly to the project as seed curations/hints.

* Adopters: If you see value in other FOSS projects being clearly defined, you can drive your projects to be clearly defined themselves. This means developing or adopting a recognizable set of conventions for expressing the relevant data. ClearlyDefined is not prescriptive, we just need a tool that can harvest whatever structure you use.

Don’t want to do any of the above? You can also:

* Compute: Got cores? Run some harvester Docker images.
* Donate: Donate to ClearlyDefined at the Open Source Initiative and support the above work.

As we look forward, there are going to be even more ways for you to engage. While we are just focused on license, source code location, and copyright holders for now, we see security, accessibility, and internationalization all being important parts of the ClearlyDefined ecosystem. If you are excited about these things, we encourage you to reach out and get engaged to help us drive that conversation.

You can always find us at clearlydefined.io, and on github.com/clearlydefined. You can also email us at clearlydefined@googlegroups.com. We’d love to hear how you want to contribute to ClearlyDefined!

You can also read over our [FAQs](https://github.com/clearlydefined/clearlydefined/wiki/FAQs) and think about [Getting Involved](https://github.com/clearlydefined/clearlydefined/wiki/Get-Involved). 