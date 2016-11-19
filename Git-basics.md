#Git basics
##Wstęp
Strona ma na celu zapoznanie osób mających niewielkie doświadczenie z gitem z jego podstawami oraz ustalenie jednolitych zasad dotyczących współpracy z danym repozytorium. Aby móc działać w ramach projektu należy mieć zainstalowane [narzędzie Git](https://git-scm.com/downloads).

##Branche
Repozytorium posiada dwa wyróżnione branche:
- **master** - służy do przechowywania aktualnej, działającej, zatwierdzonej wersji aplikacji.
Dostęp do niego mają Marcin C oraz Paweł Bogdan.

- **develop** - jest przeznaczony dla deweloperów. Z niego należy tworzyć własne branche, do niego mergować.

##Dostęp do repozytorium
Z Git możemy korzystać za pomocą dowolnej konsoli systemowej. Instalując Gita otrzymujemy również Git Bash, nie jest to najlepsza konsola na świecie, ale ładnie koloruje i opisuje parametry związane z Gitem np. wybrany branch, dlatego polecam ją na początek.  
Uwierzytelnienie przed github z poziomu konsoli jest możliwa na dwa sposoby: [HTTPS oraz SSH](https://help.github.com/articles/set-up-git/#next-steps-authenticating-with-github-from-git).

Podstawowe operacje można wykonywać również z poziomu Intellij za pomocą [Git Integration](https://www.jetbrains.com/help/idea/2016.2/using-git-integration.html)

##Klonowanie repozytorium
Aby rozpocząć pracę z repozytorium należy sklonować branch develop na lokalny dysk. Z poziomu konsoli możemy to zrobić za pomocą komend (repozytorium zostanie skopiowane do katalogu _MaplePlugin_ nowo utworzonego w katalogu, w którym aktualnie jesteśmy):
- wersja HTTPS: _git clone https://github.com/Java2016-2017-grupa-1/MaplePlugin.git -b develop_
- wersja SSH: _git clone git@github.com:Java2016-2017-grupa-1/MaplePlugin.git -b develop_

##Tworzenie i nazywanie branchy
W sytuacji, gdy chcemy zakodzić nowy fragment aplikacji, przechodzimy na github do zakładki _Issues_, wybieramy interesujące nas zadanie, przypisujemy do niego swój profil (poprzez _Assign_) a następnie tworzymy nowy branch przeznaczony na dane zadanie.  
Możemy to zrobić na dwa sposoby:  
#### Z poziomu konsoli. W tym celu: 

* przechodzimy do katalogu z repozytorium za pomocą komendy _cd_
* przełączamy się na brancha _develop_ za pomocą komendy _git checkout develop_
* jeżeli nie jesteśmy pewni, że nasz lokalny _develop_ jest aktualny, aktualizujemy go komendą _git pull origin develop_
* tworzymy nowy branch za pomocą komendy: _git checkout -b new_branch_name_  
UWAGA: nowy branch powinien mieć nazwę zgodną z numerem issue z listy, przykład: _issue#4_

#### Z poziomu github:
* tak jak opisano [tutaj](https://help.github.com/articles/creating-and-deleting-branches-within-your-repository/) (należy wcześniej przełączyć się na branch _develop_)

##Commitowanie

