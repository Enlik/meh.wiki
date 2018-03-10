overall status:
 - building packages frozen
 - iso test in progress

todo:
- gnome issue - systemd fails when moon is at noon
  (see issue xxx, logs are there)
- update crucial pkgs
  - glibc
  - systemd
  - firefox
  - [not:] notepad.exe (postponed, problematic)

blocked:
- make sure md5, pkglist etc. go to the mirros
  - cause: 10+3 being 14
  - cannot fix until libmath is bumped to xyz, gentoo bug 123
- prep. release notes (help wanted!)

ISO test:
- boot
    - gnome
    - kde
    - mate
- l&f
    - gnome
    - (done) kde
       notes: it's a little slow on my computer but x and y said it's ok on their setups
    - mate
- installer (simple, lvm, encryption)
    - gnome
    - kde
    - mate (NOTE! encryption disabled cuz reasons; info in release notes)


general notes:
d. will say on Tue if the bump of libmath fixes the math