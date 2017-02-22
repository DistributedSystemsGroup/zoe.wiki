The origins of Zoe are those of a prototype built for research purposes. Now, at [Eurecom](http://www.eurecom.fr/ds/), it is being used for teaching activities and laboratories, by PhD students and other researches. To satisfy these needs, Zoe needs to grow into a solid product with a set of standard features.

This page lists the features we are planning, divided in two parts. First are the items that we are developing in the current release cycle, then everything else, that still has to find a release slot or needs more time to mature.

## Currently under development --> targeting end of February 2017

* Update Docker API and develop new backend for Swarm 1.2.6: Docker is known to break APIs even between minor version releases, a new backend duplicates lots of code, but gives us a clean upgrade path
* Update ZApps and their format: for reasons of visibility, maintainability, automatic building, testing and recent changes to Zoe internal we need to revise ZApps and their distribution mechanism. We are planning to build and deploy a packaging mechanism that would help working with ZApps, without having to dig through the current zoe-applications repository.
* User-level web interface: improve the user interface so users are able to list available ZApps and run them
* Guest users: re-enable the guest role and implement a basic quota of one ZApp at a time

## Other features planned, but without a release date yet

* Zoe backend: Swarm is in maintenance mode and alternative backends do not offer the low-level capabilities Zoe needs, especially for developing our research roadmap. For this reason we need a custom backend that Zoe can use to talk directly with the Docker engines on each host of the cluster.
* Availability zones: Administrators should be able to partition resources to isolate certain users
* Mark hosts as offline: to upgrade the host operating system and perform other maintenance operations, administrators should have the ability of temporarily taking an host offline
* User roles and quotas: increment the current user management with the possibility of defining custom roles and quotas on the number and size of ZApps that each user belonging to a certain role can run simultaneously
* Priorities: implement a multi-queue scheduler to manage queues of ZApps with different priorities.  The focus for this bullet point is more on the administrator/sysdamin manageability than on having fancy scheduling techniques.
* Scripting and APIs: advanced users want to run scripted experiments on Zoe. Improve the APIs and the scripting usability of the command-line tools
* Storage: workspaces have many limitations and permission problems. Is there a better way to do storage for ZApps?