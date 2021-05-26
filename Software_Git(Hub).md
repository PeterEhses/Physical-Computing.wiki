# git

Einen Überblick gibt es unter [https://training.github.com/](https://training.github.com/) (häufigste Befehle, configuration am Anfang, ...)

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

[https://github.com/](https://github.com/)

Github bietet neben den ganzen exta-features wie wiki, issues, action, ... im grunde einen remote git Server, also eine "definitive version" von eurem Projekt, die ihr euch runterladen könnt, auf die ihr eure Änderungen hochladen könnt und die ihr teilen könnt.
[Github bietet außerdem ein kleines (werbe)geschenkpaket für studierende](https://education.github.com/pack)

Es bestehen Alternativen zu Github, die ihr auch nutzen könnt. z.B. GitLab. 

## git(hub) in vscode

Wie man die Github Extension und damit Funktionen in VSCode ans laufen bekommt ist [hier erklärt](https://code.visualstudio.com/docs/editor/github).

Einen strukturierten Überblick über alle vsCode+Github features gibt es [hier](https://vscode.github.com/)

Wir nutzen eigentlich nur "Publish Repository" und den einfachen Push/Pull workflow. [1](https://www.youtube.com/watch?v=3BBvBwDW4CY) [2](https://youtu.be/TUYt4oXLxQs)

## Readme Dateien

Unseren Repositories fügen wir (zumindest wenn wir sie Teilen / Veröffentlichen / Abgeben wollen) eine Readme Datei mit wichtigen Informationen hinzu. 
Ein Beispiel ist die von [FastLED](https://github.com/FastLED/FastLED/blob/master/README.md). 

Eine Readme Datei enthält wichtige Infos zu unserem Projekt und kann Informationen zu Autor, Lizenz und Quellen beinhalten, weinn die nicht woanders stehen.

Readme dateien werden in Markdown geschrieben, damit der Text formatiert ist und z.B. Bilder eingefügt werden können. (Diese Wiki ist auch in markdown geschrieben)

[Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

Um beim Schreiben von Markdown in vsCode zu helfen gibt es Plugins wie Markdown Preview Plus und Markdown All in One, die ich euch zu nutzen rate. 

## Github Wiki
