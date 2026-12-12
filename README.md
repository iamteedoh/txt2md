# txt2md

[![CI](https://github.com/iamteedoh/txt2md/actions/workflows/ci.yml/badge.svg)](https://github.com/iamteedoh/txt2md/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-%E2%9D%A4-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/iamteedoh)
[![Patreon](https://img.shields.io/badge/Patreon-support-f96854?logo=patreon)](https://patreon.com/iamteedoh)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/iamteedoh)

> [!IMPORTANT]
> **Contribution & Maintenance Policy:** This project is solo-maintained on a best-effort basis.
> - **Bug fixes only:** Pull requests are only accepted for bugs that have a **confirmed** GitHub Issue first.
> - **Feature requests:** Share ideas in [GitHub Discussions (Ideas)](https://github.com/iamteedoh/txt2md/discussions/categories/ideas) — unsolicited feature PRs will be closed without review.
> - **Want custom features?** Forking under the AGPLv3 license is welcomed and encouraged (forks are self-supported).
>
> Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

This Python script converts any file that ends in .txt to .md but also converts any file that ends in .md from html format to markdown format

You need to run this script in the folder you have your files. The idea of this script was to use [Notes Exporter App](http://writeapp.net/notesexporter/) to export all notes created in Apple Notes App to a folder. Once the files were all exported, I realized the files all ended in `.txt` filename extensions but also prepended with `Notes` for every file name. Also, anything in Notes that uses rich text formatting seems to use HTML formatting behind the scenes. So I need to do the following:

* Export files using [Notes Exporter App](http://writeapp.net/notesexporter/)
* Rename all files that start with `Notes` and end in `.txt` to just the filename and end it with `.md` (eg - NotesFilename.txt to Filename.md)
* All converted files that end in `.md` should be scanned and if the file contains any `.html` formatting, convert it to markdown and keeping the same filename

Of course, you'll have to tweak the script to fit your needs. This was a quick hack and a good start. The script can be condensed. It's just longer here because as I made progress, I had to append additional steps.

### Notes

* You need to install `html2text` on your Mac by running the following command: `pip3 install html2text`
* Lines 8, 11, 15, 16, 20 can all be modified to fit your needs
* Lines 36 and 44 are commented because I tried to use `utf-8` but looks like you get an exception so I used `latin-1` instead. You can try `utf-8` if you'd like by uncommenting it and commenting `latin-1`
* Line 49 can also be modified to specify the location of your files
* Make sure you specify where you python env is located by running the following command `which python3` and add that value to line 1 of the script

## Contributing

Bug fixes for confirmed issues are welcome — please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. Feature requests belong in [GitHub Discussions (Ideas)](https://github.com/iamteedoh/txt2md/discussions/categories/ideas).

## Security

Please report security vulnerabilities privately through GitHub's [Report a vulnerability](https://github.com/iamteedoh/txt2md/security/advisories/new) form rather than public issues. See [SECURITY.md](SECURITY.md) for details.

## License

This project is licensed under the [GNU Affero General Public License v3.0](LICENSE).
