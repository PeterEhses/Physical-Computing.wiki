---
spellcheck: off
---
# git

## getting started

### [Was ist Version Control?](https://www.atlassian.com/git/tutorials/what-is-version-control)

### [git installieren](https://www.atlassian.com/git/tutorials/install-git)

#### Linux
`apt-get install git`

#### Windows
[Download](https://gitforwindows.org/)

#### OS X
[Download](https://sourceforge.net/projects/git-osx-installer/files/)

#### Github creds einrichen
User speichern mit:
`git config --global user.name "PeterEhses"`
Passwörter speichern wenn man mag:
[Anleitung](https://docs.github.com/en/github/getting-started-with-github/caching-your-github-credentials-in-git)

### Übliche git Befehle

* **Ein Repo klonen**
  `git clone <repo> (<dir>)`
  Erstellt eine lokale Kopie im Ordner `<dir>` vom Repository `<repo>`
* **Änderungen vom Remote abrufen**
  `git pull`
  Alle Änderungen vom remote "origin" werden in die lokale Version übernommen.
* **Änderungen zum Remote übertragen**
  `git push`
  Alle "Staged Changes" werden ins remote "origin" übertragen.

# GitHub

## Github Wiki
