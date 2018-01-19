## Supported Release Channels
We support two release channels:
* a **stable** channel to which we want to release every 2 weeks.
	* Version pattern: `x.y.z`
	* Example: `1.2.0`
* an **unstable** channel containing all the latest changes that will go into the next stable release. Releases in this channel are tagged with a version that indicates the next stable release we are working towards.
	* Version pattern: `x.y.z-beta-[rolling number]`
	* Example: 1.2.0-beta-4


## Implementation / Automation
Both release channels are supported with only the master branch. By default releases are published to the unstable channel. Publishing to the stable channel can be controlled through git tags. The CI system needs to inspect the last git commit to decide which release channel it is publishing to:
1. If the last commit is tagged with the pattern `x.y.z`, then artifacts (CLI package + docker images) are published with this version number. This represents the stable channel.
2. If the last commit is not tagged with this pattern, then build artifacts with the version pattern for the unstable channel. 

