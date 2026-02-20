This is the sequence of steps to be followed for creating a new version of the CMSIS-Toolbox:

1. Create the `cbuild` release:
- Ensure the [copyright year](https://github.com/Open-CMSIS-Pack/cbuild/blob/51b661bdbd944d668b0ba60fca3a700a9e3ebe93/cmd/cbuild/version.go#L11) is up-to-date.
- Set the tag `v<version>` and write the change log:
https://github.com/Open-CMSIS-Pack/cbuild/releases/new

2. If needed, create the `debug-adapter-registry`:
- Ensure [schemas](https://github.com/Open-CMSIS-Pack/debug-adapter-registry/tree/main/schemas) versions are up-to-date, otherwise create a PR and get it reviewed and approved.
- Create the `debug-adapter-registry` release by setting the tag `v<version>`:
https://github.com/Open-CMSIS-Pack/debug-adapter-registry/releases/new

3. Update `projmgr` sources (create a PR and get it reviewed and approved):
- Update versions in yml [schemas](https://github.com/Open-CMSIS-Pack/devtools/tree/main/tools/projmgr/schemas)

4. Create the `projmgr` release by setting the tag `tools/projmgr/<version>` and writing the change log:
https://github.com/Open-CMSIS-Pack/devtools/releases/new

5. Create a tag for yml schemas in the format `schemas/projmgr/<version>`, for example by updating the previous `projmgr` release in GitHub and adding a tag.

6. Update `buildmgr` sources (create a PR and get it reviewed and approved):
- Update `cpackget_version`, `cbuild2cmake_version`, `cbuild_version`, `csolution_version`, `cbridge_version` in the [create_installer](https://github.com/Open-CMSIS-Pack/devtools/tree/main/tools/buildmgr/cbuildgen/installer/create_installer.sh) and [make_deb](https://github.com/Open-CMSIS-Pack/devtools/tree/main/tools/buildmgr/cbuildgen/installer/make_deb) scripts.
- Update `Revision History` in [doxygen sources](https://github.com/Open-CMSIS-Pack/devtools/blob/main/tools/buildmgr/docs/doxygen/Build/src/General.txt).
- Ensure the copyright year of each updated tool is also up-to-date.

7. Create the `buildmgr` release by setting the tag `tools/buildmgr/<version>` and writing the change log:
https://github.com/Open-CMSIS-Pack/devtools/releases/new

8. Update `cmsis-toolbox` sources (create a PR and get it reviewed and approved):
- Update tag versions of every tool in 'Download \<tool> release asset' jobs and download URL of [PACK.xsd](https://github.com/Open-CMSIS-Pack/Open-CMSIS-Pack-Spec/tags) in [toolbox.yml](https://github.com/Open-CMSIS-Pack/cmsis-toolbox/blob/main/.github/workflows/toolbox.yml)

9. Create the `cmsis-toolbox` release by setting the tag `<version>` and writing the change log:
https://github.com/Open-CMSIS-Pack/cmsis-toolbox/releases/new

