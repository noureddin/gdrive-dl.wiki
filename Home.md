# Gdrive-dl
Welcome to the gdrive-dl project's wiki page.

## Description
Gdrive-dl, simply, aims to solve a specific problem, downloading a Google Drive™ public folder with its contents, recursively, without needing any authentication of any type. You don't need to use a Google™ account to download a public folder.

## TODO
### Short-Term TODOs:
before (or maybe just after) the first stable release

- [ ] Sync support.
   (move files and folder, that no longer exist on the Drive™ folder, to a trash folder in the local folder).
- [ ] List the contents of the Drive™ folder.
- [ ] Make `help` printed only once.
- [x] \(Partially done\) Complete the help & documentations.
- [x] \(Partially done\) Decode special characters, e.g. `&quot;` to `"` , and `&#39;` to `'`.
- [x] \(Partially done\) Change some special characters, e.g. `:` and `/` to `-`.

### Long-Term TODOs:
after the first stable release

- [ ] Support Google™ Documents.
- [ ] Use POSIX-compatible shell (/bin/sh) for more portability.
- [ ] Improve `debug` mode.
- [ ] Improve `update`.
- [ ] Port to a more cross-platform language like Perl or Python.
- [ ] Support sub-folders and sub-files in `choose` & `exclude`.
- [ ] Allow overwriting files on some condition, e.g. if the file on the Drive™ is newer.
- [ ] Allow switching between full-path or relative-path, in `Now in downloading/folder/`.
- [ ] Provide more switches to customize the output font format (e.g. weight, color).
- [ ] Support continuing the download of the big files that need confirmation.


We are not associated, in any way, with Google Inc.  
Google and Google Drive are registered trademarks of Google Inc.

For more information see [ReadMe](https://github.com/noureddin/gdrive-dl/blob/master/README.md).