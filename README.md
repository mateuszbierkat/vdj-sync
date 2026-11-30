# VDJ Sync

Aplikacja na macOS do przenoszenia biblioteki VirtualDJ między dwoma Macami przez pendrive lub dysk zewnętrzny.

**MacBook Main → dysk zewnętrzny → MacBook Backup**

[Pobierz najnowszą wersję](https://github.com/mateuszbierkat/vdj-sync/releases/latest)

## Co robi program?

- Pozwala wybrać dysk zewnętrzny oraz kilka lokalizacji muzyki — sam wykrywa je na podstawie bazy i playlist VirtualDJ.
- Synchronizuje muzykę, bazę VirtualDJ, playlisty i ustawienia.
- Odtwarza położenie plików na koncie MacBooka Backup i dopasowuje odwołania VirtualDJ przy różnych nazwach kont.
- Przenosi mapowania kontrolerów i klawiatury oraz definicje urządzeń i pady.
- Pokazuje podgląd zmian przed synchronizacją z podsumowaniem, postęp operacji i wynik weryfikacji. Podgląd porównuje rozmiar i datę zmiany plików (sekundy); opcjonalnie dokładnie, bajt po bajcie.
- Sprawdza wolne miejsce na pendrivie i na MacBooku Backup przed kopiowaniem oraz powiadamia o końcu długiej operacji.
- Po zakończeniu podaje liczbę nowych, zmienionych i przeniesionych do Kosza plików.
- Przenosi nadmiarowe pliki celu do systemowego Kosza.
- Podczas podglądu i synchronizacji nie pozwala Macowi zasnąć z bezczynności (zamknięcie klapy nadal go usypia).
- Pobiera i instaluje aktualizacje z poziomu aplikacji, bez tokenu GitHub.

Synchronizacja jest jednokierunkowa. MacBook Main jest źródłem, a MacBook Backup otrzymuje jego stan. Zmiany wykonane wyłącznie na MacBooku Backup nie są przenoszone na MacBook Main. Pendrive służy do kolejnych aktualizacji tej samej kopii — nie trzeba go czyścić przed każdym użyciem.

## Pobieranie i instalacja

1. Otwórz [najnowsze wydanie](https://github.com/mateuszbierkat/vdj-sync/releases/latest).
2. W sekcji **Assets** pobierz plik `VDJ-Sync-macOS-<wersja>.zip`.
3. Rozpakuj ZIP i otwórz folder `VDJ-Sync`.
4. Przenieś **VDJ Sync.app** do folderu **Aplikacje** i uruchom.
5. Powtórz instalację na drugim Macu.

Paczka zawiera aplikację dla procesorów **Apple Silicon i Intel**. Do pobrania i aktualizacji nie jest potrzebne konto GitHub. Pozycje „Source code” w wydaniu są archiwum plików repozytorium, a instalator aplikacji znajduje się w paczce wskazanej powyżej.

Do automatycznej instalacji aktualizacji potrzebny jest zapis w folderze aplikacji. Jeśli folder systemowy jest niezapisywalny, umieść aplikację w folderze `~/Applications` swojego użytkownika.

## Lokalizacje muzyki — od wersji 1.8.0

Muzyka może leżeć w kilku miejscach. Na MacBooku Main program sam sprawdza bazę i playlisty VirtualDJ i proponuje lokalizacje (przycisk **Wykryj z VirtualDJ**). Lokalizacje można też dodawać (**Dodaj folder…**) i usuwać (**−**). Przycisk **Pliki…** pokazuje, co zostanie skopiowane z danej lokalizacji.

Każda lokalizacja ma jeden z dwóch trybów:

- **Cały folder** — kopiowane jest wszystko, co leży w folderze, także utwory jeszcze niedodane do VirtualDJ. Dobre dla uporządkowanej biblioteki, np. **Muzyka/Biblioteka DJ**.
- **Tylko pliki dodane do VDJ** — kopiowane są wyłącznie pliki muzyczne i wideo z bazy oraz playlist VirtualDJ. Dla Pobranych, Biurka i Dokumentów dostępny jest tylko ten tryb, żeby nie kopiować instalatorów, dokumentów i innych plików.

Każdy plik trafia na MacBook Backup w to samo miejsce względem katalogu użytkownika, np. **Pobrane/utwór.mp3** → **Pobrane/utwór.mp3**. Konta mogą mieć różne nazwy. Program dopasowuje odwołania w bazie, playlistach i tekstowych ustawieniach VirtualDJ, a sam eksport pozostaje w postaci źródłowej.

W lokalizacjach „Cały folder” MacBook Backup jest pełną kopią — nadmiarowe pliki trafiają do Kosza. W lokalizacjach „Tylko pliki dodane do VDJ” do Kosza trafiają wyłącznie pliki, które VDJ Sync wcześniej sam tam skopiował. Inne pliki na MacBooku Backup, np. w Pobranych, nie są ruszane.

Podgląd zmian ostrzega o utworach z VirtualDJ na innych dyskach (nie są przenoszone), poza wybranymi lokalizacjami oraz o wpisach w bazie wskazujących nieistniejące pliki. Foldery poza katalogiem użytkownika i dowiązania symboliczne nie są obsługiwane.

Na MacBooku Backup wybierz dysk i sprawdź wyświetlone **Lokalizacje muzyki na tym Macu**. Jeśli eksport został wykonany po otwarciu programu, kliknij **Odczytaj dysk**.

**Przed kolejnym eksportem zaktualizuj program na obu komputerach do najnowszej wersji.** Starsze wersje nie obsługują nowego formatu eksportu. Dotychczasowego dysku nie trzeba ponownie przypisywać. Przy pierwszym podglądzie na MacBooku Main dysk zostaje przestawiony na nowy układ samą zmianą nazw — niezmieniona muzyka nie jest przesyłana od początku.

## Pierwsza konfiguracja dysku

1. Zamknij VirtualDJ przez **⌘Q**.
2. Podłącz dysk zewnętrzny do MacBooka Main.
3. W VDJ Sync wybierz **MacBook Main**, wskaż dysk i sprawdź listę lokalizacji muzyki.
4. Użyj **Przypisz nowy dysk…** tylko przy pierwszej konfiguracji nowego dysku.
5. Wykonaj **Podgląd zmian**, sprawdź listę, a następnie wybierz **Synchronizuj**.

Dysk zostaje przypisany do komputera źródłowego. Ten sam dysk wykorzystuje się przy kolejnych synchronizacjach.

## Kolejne synchronizacje

### Na MacBooku Main

1. Zamknij VirtualDJ przez **⌘Q** i podłącz przypisany dysk.
2. Wybierz **MacBook Main** i sprawdź listę lokalizacji muzyki.
3. Kliknij **Podgląd zmian**, sprawdź listę i ostrzeżenia, a potem **Synchronizuj**.
4. Poczekaj na komunikat o gotowym eksporcie i wysuń dysk.

### Na MacBooku Backup

1. Zamknij VirtualDJ przez **⌘Q** i podłącz dysk z gotowym eksportem.
2. Wybierz **MacBook Backup**, wskaż dysk i sprawdź automatycznie odczytane lokalizacje.
3. Kliknij **Podgląd zmian**, a następnie **Synchronizuj**.
4. Po komunikacie o gotowym imporcie możesz uruchomić VirtualDJ.

Nie trzeba ręcznie tworzyć i przywracać backupu VirtualDJ. Program synchronizuje bezpośrednio zarządzane pliki profilu, w tym `database.xml`, `settings.xml`, listy i mapowania.

## Dziennik i aktualizacje

Dziennik podąża za nowymi wpisami. Po ręcznym przewinięciu w górę śledzenie zatrzymuje się. Przycisk ze strzałką w dół wraca do najnowszych wpisów i wznawia śledzenie.

Aby wyszukać nowe wydanie, wybierz **Aktualizacje → Sprawdź teraz**. Gdy aktualizacja jest dostępna, wybierz **Aktualizuj**. Aplikacja pobiera paczkę, sprawdza jej integralność, instaluje ją i uruchamia się ponownie.

## Zasady przechowywania danych

Usunięte ze źródła pliki są przy synchronizacji przenoszone z celu do systemowego Kosza. Program nie tworzy folderów „old” ani archiwum kolejnych stanów. Poprzednie wersje nadpisywanych plików nie są zachowywane. Synchronizacja nie zastępuje niezależnej kopii zapasowej komputera źródłowego.
