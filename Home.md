# Welcome to the jarvis-pkg wiki!

Jarvis-pkg is a system for installing and managing packages which have multiple installation
methods or nontrivial installation pipelines unsupported by spack. Jarvis-pkg supports
both building from source and installing from distro-specific binaries using the system's
package manager.

When installing a new package, jarvis-pkg will build all packages not already installed
on the system from source by default. This minimizes the assumption of root privileges
without discarding the software already on the system.

Users can register externally-built libraries or modulefiles to allow jarvis-pkg to take
full advantage of the software already installed on the system.