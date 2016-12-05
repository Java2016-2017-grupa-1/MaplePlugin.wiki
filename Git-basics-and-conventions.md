##Wstęp
Strona ma na celu zapoznanie osób mających niewielkie doświadczenie z gitem z jego podstawami oraz ustalenie jednolitych zasad dotyczących współpracy z danym repozytorium. Aby móc działać w ramach projektu należy mieć zainstalowane [narzędzie Git](https://git-scm.com/downloads).

##Branche
Repozytorium posiada dwa wyróżnione branche:
* **master** - służy do przechowywania aktualnej, działającej, zatwierdzonej wersji aplikacji.
Dostęp do niego mają Marcin Chojnacki oraz Paweł Bogdan.

* **develop** - jest przeznaczony dla deweloperów. Z niego należy tworzyć własne branche.

##Dostęp do repozytorium
Z Git możemy korzystać za pomocą dowolnej konsoli systemowej. Instalując Gita otrzymujemy również Git Bash, nie jest to najlepsza konsola na świecie, ale ładnie koloruje i opisuje parametry związane z Gitem np. wybrany branch, dlatego polecam ją na początek.  
Uwierzytelnienie przed github z poziomu konsoli jest możliwa na dwa sposoby: [HTTPS oraz SSH](https://help.github.com/articles/set-up-git/#next-steps-authenticating-with-github-from-git).

Podstawowe operacje można wykonywać również z poziomu Intellij za pomocą [Git Integration](https://www.jetbrains.com/help/idea/2016.2/using-git-integration.html)

##Klonowanie repozytorium
Aby rozpocząć pracę z repozytorium należy sklonować branch develop na lokalny dysk. Z poziomu konsoli możemy to zrobić za pomocą komend (repozytorium zostanie skopiowane do katalogu _MaplePlugin_ nowo utworzonego w katalogu, w którym aktualnie jesteśmy):
* wersja HTTPS: **_git clone https://github.com/Java2016-2017-grupa-1/MaplePlugin.git -b develop_**
* wersja SSH: **_git clone git@github.com:Java2016-2017-grupa-1/MaplePlugin.git -b develop_**

##Tworzenie i nazywanie branchy
W sytuacji, gdy chcemy zakodzić nowy fragment aplikacji, przechodzimy na github do zakładki _Issues_, wybieramy interesujące nas zadanie, przypisujemy do niego swój profil (poprzez _Assign_) a następnie tworzymy nowy branch przeznaczony na dane zadanie.  
Możemy to zrobić na dwa sposoby:  
#### Z poziomu konsoli. W tym celu: 

* przechodzimy do katalogu z repozytorium za pomocą komendy **_cd_**
* przełączamy się na brancha _develop_ za pomocą komendy **_git checkout develop_**
* aktualizujemy nasz lokalny _develop_ komendą **_git pull origin develop_**
* tworzymy nowy branch za pomocą komendy: **_git checkout -b new_branch_name_**  
UWAGA: nowy branch powinien mieć nazwę zgodną z numerem issue z listy.  
Przykład: dla issue o numerze #4 branch powinien mieć nazwę _issue_4_.

#### Z poziomu github:
* tak jak opisano [tutaj](https://help.github.com/articles/creating-and-deleting-branches-within-your-repository/) (należy wcześniej przełączyć się na branch _develop_)

##Commit
W czasie pracy nad danym zadaniem możemy co pewien czas aktualizować nasz issue branch za pomocą polecenia _commit_.  
Listę zmian, jaką poczyniliśmy względem aktualnego stanu issue brancha, możemy sprawdzić poleceniem **_git status_**.  
Pliki, których zmiany chcemy uwzględnić w commicie dodajemy za pomocą komendy **_git add <filename>_** (aby uwzględnić wszystkie pliki możemy użyć **_git add ._** lub **_git add *_** ).  
Teraz możemy zaktualizować issue branch za pomocą **_git commit -m "treść wiadomości dla commita"_**.

##Push oraz Pull request
Chcąc wysłać nasz kod do repozytorium, używamy polecenia _push_. Przesłana zostanie wersja zgodna z ostatnim commitem na danym branchu. Nie należy pushować brancha _develop_ a jedynie branche przeznaczone na poszczególne issue.  
W celu zaktualizowania issue brancha na githubie używamy komendy **_git push origin issue_branch_name_**.  
Jeżeli operacja zakończy się pomyślnie, od tej pory github będzie przechowywał issue branch z uwzględnieniem wszystkich commitów zatwierdzonych przed pushem.

Repozytorium jest zintegrowane z narzędziem Travis CI, dzięki czemu możemy na bieżąco obserwować stan naszego kodu. Po każdym pushu wykonywane są na danym branchu komendy zgodnie z zawartością pliku **_.travis.yml_**. W zakładkach [Branches](https://github.com/Java2016-2017-grupa-1/MaplePlugin/branches) oraz [Commits](https://github.com/Java2016-2017-grupa-1/MaplePlugin/commits/develop) pojawiać się będą znaczniki określające status danego builda. Po kliknięciu na znacznik, możemy wyświetlić jego [szczegóły](https://travis-ci.org/Java2016-2017-grupa-1/MaplePlugin). Ponadto status brancha develop jest wyświetlany na głównej stronie w pliku README.md.

Jeżeli uznamy, że nasza praca nad wybranym zadaniem jest zakończona, a wysłany kod gotowy do włączenia do aplikacji, na platformie github w zakładce _Code_ wybieramy z listy dany issue branch, a następnie klikamy obok przycisk _New pull request_. Po przekierowaniu na nową stronę upewniamy się, że jako base wybrany jest _develop_ oraz czy nie występują żadne konflikty (zielona adnotacja _Able to merge_). Jeżeli tak, możemy stworzyć pull request, który po weryfikacji zostanie zatwierdzony. Wynikiem tej operacji będzie dołączenie zmian z danego issue brancha do brancha _develop_.

Może zdarzyć się również sytuacja, w której między issue branchem a _develop_ wystąpią konflikty. Oznacza to, że _develop_ został zaktualizowany od czasu pobrania go na dysk, a obszary naniesionym zmian pokrywają się z naszymi. Należy wówczas zaktualizować lokalny _develop_ za pomocą komendy **_git pull origin develop_**, przełączyć się na issue branch, a następnie wykonać polecenie **_git merge develop_**. Zakończy się ono niepowodzeniem, będziemy mogli jednak prześledzić miejsca, w których występują konflikty. Po ich usunięciu wykonujemy ponownie commit, push oraz tworzymy pull request.



