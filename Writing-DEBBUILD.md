# Guide to writing pkgmany package.
> You can find the possible values of the variables on https://www.debian.org/doc/debian-policy/ch-controlfields.html#source-package-control-files-debian-control
## Description of all possible variables, arrays and functions:

**control file(variables)** \
`debname` : Name of package — _Package: firefox_ \
`debver` : Package version — _Version:XXXX_ \
`devrel` : Package release — _Version:XXXX-x_ \
`debarch` : Package architecture — _Architecture: amd64_ \
`debpri` : Package priority — _Priority: optional_ \
`debsec` : Package section — _Section: web_ \
`debrec` : Package recommended packages — _Reccomends: ffmpeg, upower_ \
`debsug` : Package suggestions — _Suggests: avahi-autoipd_ \
`debcon` : Package conflicts with other package(s) — _Conflicts: firefox-bin_ \
`debbrk` : Package breaks with this package — _Breaks: firefox-esr_ \
`debprv` : Package provided names — _Provides: www-gnome-browser_ \
`debrep` : Package replaces with other package(s) — _Replaces: google-chrome_ \
`debdeps` : Package dependencies — _Depends: pulseaudio, xorg-xserver_ \
`url` : Package original home url \
`maintainer` : Package maintainer — _Artemii Sudakov <finziyr@yandex.ru>_ \
`debdesc` : Package description — _Description: Safe and easy web browser from Mozilla_
***
**control file(arrays)** \
`sources` : List of required files to build the package \
`sources=("wget:firefox.tar.bz2:https://ftp.mozilla.org/pub/firefox/releases/$debver/linux-x86_64/en- US/firefox-$debver.tar.bz2")`
> sources=('download_method:file/dir_save_to:download_url' 'downlo...')

_Possible download methods_:
1. wget
2. curl
3. git (cloning)

`sha256sums` : List of sha256 hash-sums to check each downloaded line in order \
`sha256sums=('03859fd56f79cb520e30bae2433b6f61f806c8f95e7576092894eb1d644e6ff1' 'SKIP')`
> sha256sums=('one' 'two' 'three')

`manydeps` : List of pkgmany-storage depedencies \
`manydeps=('gtk3' 'wayland')`
> manydeps=('firstpackage' 'secondpackage' 'thirdpackage')

`makedepends` : List of package dependencies required for building \
`makedepends=('bash' 'valac' 'pkgconfig')`
> makedepends=('firstpackage' 'secondpackage' 'thirdpackage')
***
**copyright file(variables)** \
`author` : Package source creator \
`year` : Copyright year(s) \
`license` : Package source license(s)
***
**other files** \
`debpostinst="` \
`"` : postinst file \
`debprerm="` \
`"` : prerm file \
`debconffiles="` \
`"` : conffiles file

**other variables** \
`pkgdir` : **build_dir/$debname/** \
`srcdir` : **build_dir/$debname-source/** \
`_rev`   : **(optional, if required specify the type of package version)** `_rev=stable` or something like this. This option will be used after creating the package. When writing to the **control** file inside **DEBIAN** directory, this `${debmany}` will turn into this `${debmany}-${_rev}`. If you still do not understand what it is, check the `opera-developer` file at [pkgmany-storage](https://github.com/BiteDasher/pkgmany-storage/blob/storage/opera-developer) repository.
`debpkg` : Only download deb and install(without compiling/building)
> An example file of this type
```
debname=teamviewer
debpkg=1
sources=('wget:teamviewer.deb:https://download.teamviewer.com/download/linux/teamviewer_amd64.deb')
sha256sums=('x')
```

Examples: firefox-bin file in pkgmany-storage repository
***
# Commands
`unpack() {` \
`}` Command to unpack and move source dirs. By default if not declared:

`tar -xf $srcdir/* -C $srcdir/`

`addfiles() {` \
`}` Command to add additional files for package. For example, .desktop or .patch. By default if not declared: nothing

`package() {` \
`}` Command for build instructions. By default if not declared: nothing

`newver() {` \
`}` Command for overwrite debver. Useful for **git** packages(also, used only in .deb creating function. If you want to overwrite the variable in the script yourself, use something of your own). By default if not declared: nothing

# Reccomendations
**Try to create files in function `addfiles` only inside `$srcdir`**

**Do not use command `mv` to move files from function `addfiles` or from directory `$srcdir`. Instead, use the `install` or `cp` command. (man install; man cp)**