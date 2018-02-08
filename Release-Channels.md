## Supported Release Channels

We support two release channels:
* a **stable** channel to which we want to release every 2 weeks.
	* Version pattern: `x.y.z` and `x.y`
	* Example: `1.2.0` and `1.2`
* an **unstable** channel containing all the latest changes that will go into the next stable release. Releases in this channel are tagged with a version that indicates the next stable release we are working towards.
	* Version pattern: `x.y-beta-[rolling number]` and `x.y-beta`
	* Example: `1.2-beta-4` and `1.2-beta`

## Running the Unstable Channel

To get access to the latest changes before a stable release, you can run the unstable channel locally.

Note that when running the `beta` channel, you might encounter unexpected behaviour.
Therefore, make sure to run a local backup using `prisma export` before, to stay on the safe side.

Checking out the unstable channel locally is as easy as this:

```
npm install -g prisma@beta
prisma local upgrade
```

Let us know if you encounter any problems on the unstable channel [by providing a bug report](https://github.com/graphcool/prisma/issues/new?template=bug.md).

## Implementation / Automation
Both release channels are supported with only the master branch. By default releases are published to the unstable channel. Publishing to the stable channel can be controlled through git tags. The CI system needs to inspect the last git commit to decide which release channel it is publishing to:
1. If the last commit is tagged with the pattern `x.y.z`, then artifacts (CLI package + docker images) are published with this version number. This represents the stable channel.
2. If the last commit is not tagged with this pattern, then build artifacts with the version pattern for the unstable channel. 

