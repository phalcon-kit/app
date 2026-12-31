# Dependency Compatibility Patches

These reviewed copies come from the locked `phalcon-kit/core` revision. Keeping
patches in the application makes fresh Composer installations reproducible;
patch resolution must not depend on an already populated `vendor/` directory.

Core declares the three Phalcon IDE-stub patches. The plugin is development-only,
as is the affected stub package.

When upgrading Core, compare its patch files with these copies, review any changes,
run `composer patches-relock`, reinstall affected packages, and commit the patch
files and `patches.lock.json` with the application lockfile. Do not disable signing
or suppress deprecations to bypass a failing compatibility check.
