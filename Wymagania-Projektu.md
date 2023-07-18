### **WYMAGANIA NIEFUNKCJONALNE PROJEKTU "BeatInquiry"**
***
1. **Zgodność z przeglądarkami**:

Aplikacja powinna działać w przeglądarkach: Google Chrome, Mozilla Firefox, Microsoft Edge, Opera.

2. **Wydajność**:

Czas ładowania strony nie powinien przekraczać 3 sekund, czas zbierania danych nie powinien zajmować dłużej niż 5 minut, czas analizy nie powinien przekraczać 2 minut.

3. **Bezpieczeństwo**:

Wszystkie dane użytkowników muszą być przechowywane i przesyłane w sposób zaszyfrowany.

4. **Skalowalność**:

Baza danych powinna być zoptymalizowana pod kątem wydajności i odpowiednio skalowalna.

5. **Integracja**: 

Aplikacja powinna posiadać interfejsy ułatwiające jej integrację z innym systemem.


### **WYMAGANIA FUNKCJONALNE PROJEKTU "BeatInquiry"**
***

1. **Rejestracja użytkowników**: 

Aplikacja powinna umożliwiać nowym użytkownikom rejestrację, podając dane takie jak adres e-mail, hasło i imię.

2. **Logowanie użytkowników**: 

Użytkownicy powinni mieć możliwość logowania się do swoich kont za pomocą adresu e-mail i hasła.

3. **Wyświetlanie strony początkowej**:

 Aplikacja powinna wyświetlać stronę początkową po zalogowaniu się użytkownika.

4. **Układ strony początkowej** - na stronie początkowej powinny znajdować się:

* Tytuł „BeatInquiry” oraz opis: „The app can be used to analyze linguistic trends in songs from chosen decade, country, and genre. Select the parameters and click Inquire to generate analysis”,
* Menu umożliwiające wybór dekady,
* Menu umożliwiające wybór kraju produkcji,
* Menu umożliwiające wybór gatunku muzycznego,
* Przycisk „Inquire”,
* Przycisk „Log Out”.

5. **Przypadki użytkowania strony początkowej**:

Po prawidłowym wybraniu parametrów i kliknięciu przycisku „Inquire” użytkownik powinien zostać przekierowany na stronę ładowania. Jeśli użytkownik nie wybierze wszystkich parametrów, po kliknięciu przycisku „Inquire” powinna pojawić się informacja o konieczności wyboru parametrów.  Po kliknięciu przycisku „Log Out” użytkownik zostanie wylogowany.

6. **Układ strony ładowania** - nNa stronie ładowania powinny znajdować się:

* Pasek postępu analizy,
* Informacja na temat przybliżonego czasu oczekiwania,
* Przycisk „Break and return”.

7. **Przypadki użytkowania strony ładowania**:

Po ukończeniu analizy użytkownik powinien zostać przekierowany do strony wyników. Po kliknięciu przycisku „Break and return” użytkownik powinien zostać przekierowany do strony początkowej.

8. **Układ strony wyników** - na stronie ładowania powinny znajdować się:

* Wyniki analizy,
* Przycisk powrotu do strony początkowej,
* Przycisk pobrania wyników analizy.

9. **Przypadki użytkowania strony ładowania**:

Po kliknięciu przycisku pobrania wyników analizy powinno rozpocząć się pobieranie pliku z wynikami analizy. Po kliknięciu przycisku powrotu do strony początkowej użytkownik powinien zostać przekierowany do strony początkowej.

10. **Wyniki analizy**:

Wyniki powinny zawierać diagram częstotliwości występowania znaczących słów w piosenkach o wybranych wcześniej parametrach. Wyniki powinny zostać przedstawione w formie tabeli.