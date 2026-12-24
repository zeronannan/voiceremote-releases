# Voice Remote Releases

Windows installers for Voice Remote: https://www.getvoiceremote.com/

## Download the latest stable version

https://github.com/zeronannan/voiceremote-releases/releases/latest/download/VoiceRemote-Setup.exe

## Release procedure (maintainers)

1. Create a new published release with tag `vX.Y.Z` (draft or prerelease is ignored by `releases/latest`).
2. Attach the installer with the fixed asset name `VoiceRemote-Setup.exe` (a version-named copy such as `VoiceRemote-Setup-X.Y.Z.exe` is optional for archiving).
3. Put version, file size and SHA-256 in the release notes.
4. The website download button uses `releases/latest/download/VoiceRemote-Setup.exe`, so a software release needs no website or Cloudflare change. Only website content changes need a new Pages/Worker upload.