### Release checklist and notes

#### Avoid last minute feature additions

Only bug fixes and testing should be done prior to a release. However, should it happen that a feature is introduced right before a scheduled release, postpone the release and make sure everything works as expected!


#### Source code
- [ ] Bump version number (common.pri)
- [ ] Prepare release notes for CHANGELOG
- [ ] Make sure all unit tests are working and are OK
- [ ] Test all features known to work and make sure they behave the same
- [ ] Update contributor list
- [ ] Update [MetaInfo](https://github.com/pencil2d/pencil/blob/master/app/data/org.pencil2d.Pencil2D.metainfo.xml)
  - [ ] Add entry for new release
  - [ ] If the new release makes visible changes to the user interface, update [the screenshot](https://github.com/pencil2d/pencil2d.github.io/blob/master/images/pencil2d-linux.png) in accordance with the [Flathub quality guidelines](https://docs.flathub.org/docs/for-app-authors/metainfo-guidelines/quality-guidelines/#screenshots) @J5lx
- [ ] Make sure 0 issues in milestone
- [ ] Add release tag to the correct commit
- [ ] Push to release branch

#### Deployment
- [ ] When renaming the AppImage, also update the plaintext metadata block at the beginning of the *.AppImage.zsync file accordingly
- [ ] Build and upload manually compiled versions:
  - [ ] 32-bit Linux AppImage
  - [ ] Legacy macOS (10.7-10.11)
  - [ ] Legacy Windows (Windows XP/Vista)
- [ ] Add downloads to the [Bitbucket mirror](https://bitbucket.org/chchwy/pencil2d)
- [ ] Update download links:
  - [ ] [Pencil2d.org](https://www.pencil2d.org/download/)
  - [ ] [Github README](https://github.com/pencil2d/pencil)
- [ ] Update packages
  - [ ] [Arch Linux](https://gitlab.archlinux.org/archlinux/packaging/packages/pencil2d) @City-busz
  - [ ] [Homebrew Cask](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/p/pencil2d.rb) (macOS) @scribblemaniac
  - [ ] [Apt (Debian/Ubuntu)](https://salsa.debian.org/debian/pencil2d) @fabiomt
  - [ ] [Flatpak](https://github.com/flathub/org.pencil2d.Pencil2D) (Linux) @J5lx @eszlari
  - [ ] [RPM (Fedora)](https://src.fedoraproject.org/rpms/Pencil2D) @musicinmybrain
  - [ ] [FreeBSD](https://cgit.freebsd.org/ports/tree/graphics/pencil2d) @yurivict
  - [ ] [KCP](https://github.com/KaOS-Community-Packages/pencil2d) (KaOS) @scribblemaniac
  - [ ] [NixOS](https://github.com/NixOS/nixpkgs/tree/master/pkgs/by-name/pe/pencil2d) @agvantibo-again

#### Social media
Make announcement with release notes (or a link to the release notes) on the following platforms:
- [ ] [Pencil2d.org News](https://www.pencil2d.org/news.html)
- [ ] [Facebook](https://www.facebook.com/groups/709024775972087/)
- [ ] [Discord](https://discord.gg/8FxdV2g)
- [ ] [Tumblr](https://pencil2d-software.tumblr.com/)
- [ ] [X](https://x.com/pencil2d)
- [ ] [Transifex](https://www.transifex.com/pencil2d/pencil2d/announcements/)
- [ ] [Youtube?](https://www.youtube.com/channel/UCexMjl4rq8OyzAc7C03uKCQ)
- [ ] IRC: Update status message at Libera Chat #pencil2d @J5lx