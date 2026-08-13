# Third-Party Notices

The RezPanel agent includes third-party Go modules. A package-level scan of the current agent build identified dependencies under permissive licenses only: MIT, Apache-2.0, and BSD-3-Clause. The release pipeline must regenerate the complete license bundle from the exact tagged module graph and include the corresponding license texts inside every archive.

The current scan covered 36 linked third-party package groups. `modernc.org/mathutil` requires an explicit BSD-3-Clause classification because its module archive does not expose a conventionally named top-level license file to the scanner. Publication must fail if any linked package has an unknown, missing, or incompatible license.

This repository-level notice is not a substitute for the version-specific license bundle shipped with each release.
