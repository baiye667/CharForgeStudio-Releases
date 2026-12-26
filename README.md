# CharForge Studio Releases

This public repository hosts CharForge Studio release notes and update packages. The source code stays in the private baiye667/CharForgeStudio repository.

Configure the workbench update page with baiye667/CharForgeStudio-Releases.

## Release format

- Tag each release as studio-vX.Y.Z.
- Attach one package named CharForge-Studio-X.Y.Z-win-x64.zip.
- Keep the version in the tag and package identical.
- Publish source-free packages only. Do not attach source archives, local configuration, credentials, or user data.
- Include user-facing release notes in the GitHub Release description.

Generate packages with tools/publish_studio_update.py from the private source repository. That tool checks the installed package manifest, removes the private source archive, and recalculates package file hashes.

No update release has been published yet.