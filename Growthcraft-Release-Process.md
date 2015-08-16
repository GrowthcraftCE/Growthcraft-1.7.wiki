#DRAFT DRAFT DRAFT

###Release Schedule

Generally we are looking to have a monthly stable release until we start to thin out all the feature requests. Our current focus is Growthcraft 2 (MC1.7.10) and will soon be adding Growthcraft 3 (MC1.8/1.9), but we will still keep Growthcraft 2 updated until the mass community moves to MC1.8/1.9.

###Versioning Scheme

2.2.1
| | ^ Growthcraft Release
| ^ Forge 1448
^ Minecraft 1.7.10

Growthcraft 3 will be for Minecraft 1.8

###Producing a Release Candidate (Snapshot)

After all of the pull requests have been merged into the development branch, the version needs to be updated in 
the .travis.yml and the build.gradle. Wait for Travis-CI to successfully build. 

###Producing a Stable Release

