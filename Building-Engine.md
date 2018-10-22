# Building 3rd Parties
All build for 3rd party libraries are included in StormForge3rdParties.sln. Just simple open solution, select mode, and build the solution will do the job. Note that there are 3 types of 3rd parties.
* Included as source code. Those 3rd party libraries are built from source code. However, if it's included by certain platform building for those platforms are not supported.
* Included as binary. Some 3rd parties only support as binary release or doesn't have any advantage when you build from source. in that case, the binaries for the library are included.
* 3rd Party Library which requires install. Usually they are listed prerequisite list.

# Building Tools
Precompiled tool binaries will be downloaded when you download from git. You only need to build tools if you modify tool source. Open StormForgeTools.sln and hit build for tools

# Building Engine
Everything you need to build engine is in StormForge.sln. You just simple open the solution and build. Android build is in same solution.

# Building Data

There are couple of types of data build depends on the step of the build process.
 1. Pre-Engine build: buildPreEngineData.cmd, This will build data for engine source code generation such as Network protocol and Result code
 1. Post-Engine build: Not implemented yet
 1. Post-Engine build: Not implemented yet


