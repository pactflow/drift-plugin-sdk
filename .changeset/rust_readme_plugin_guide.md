---
rust: patch
---

# Point the crate's documentation at the plugin guide, and correct its README

The README and the crate documentation link to the new plugin guide. The README now says the crate is on crates.io,
explains where a plugin gets its copy of the WIT, where `wit-bindgen` puts the generated types, and how to keep the
export glue out of host test builds.
