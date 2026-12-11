# Komunikator allegro-bot - dokumentacja aplikacji (Allegro REST API)

Aplikacja wewnętrzna, tworzona wyłącznie na potrzeby własnych kont sprzedawcy. Nie jest udostępniana innym sprzedawcom
ani nie świadczy usług osobom trzecim.

- **Nazwa aplikacji w panelu Allegro:** `Komunikator allegro-bot`
- **Właściciel:** `LIM s.c.`
- **Kontakt:** `yodeco@lim-czestochowa.com.pl`
- **Nagłówek User-Agent:** `Komunikator-allegro-bot/1.0 (+https://github.com/YoMan12/allegro-app-docs/)`

## Do czego służy
Aplikacja jest kanałem komunikacji z klientami własnych kont sprzedawcy. Pobiera wiadomości od kupujących, pokazuje je
pracownikowi w prywatnym komunikatorze firmy razem z danymi potrzebnymi do odpowiedzi (oferta, zamówienie, status
przesyłki), a po akceptacji pracownika wysyła odpowiedź do klienta. Propozycję odpowiedzi przygotowuje asystent,
ale **żadna wiadomość nie jest wysyłana bez kliknięcia pracownika**. Aplikacja niczego nie zmienia w ofertach,
zamówieniach, przesyłkach ani ustawieniach kont (dostęp wyłącznie do odczytu, poza wysyłaniem wiadomości).

Działa na prywatnym serwerze sprzedawcy.

## Autoryzacja
- OAuth 2.0, **Device Flow** (aplikacja działa na serwerze, bez przeglądarki).
- Każde konto sprzedawcy autoryzuje aplikację samodzielnie, jednorazowo, po zalogowaniu na swoje konto Allegro.
- Tokeny (w tym refresh token) są przechowywane wyłącznie na prywatnym serwerze sprzedawcy, z ograniczonym dostępem.
  Nie są udostępniane, kopiowane do repozytoriów ani wysyłane osobom trzecim.

| Uprawnienie | Po co |
|---|---|
| `allegro:api:messaging` | odczyt wiadomości od kupujących i wysyłanie odpowiedzi zatwierdzonych przez pracownika |
| `allegro:api:orders:read` | odczyt zamówienia, którego dotyczy wiadomość (zawartość, status, dostawa), aby odpowiedzieć zgodnie z faktami |
| `allegro:api:shipments:read` | odczyt numeru przesyłki i jej statusu, aby odpowiadać na pytania o dostawę |
| `allegro:api:sale:offers:read` | odczyt własnej oferty, której dotyczy pytanie (opis, parametry), aby odpowiedzieć zgodnie z ofertą |
| `allegro:api:sale:settings:read` | odczyt cenników dostawy i czasu wysyłki własnego konta, aby odpowiadać na pytania o koszt i termin dostawy |
| `allegro:api:billing:read` | odczyt opłat i rozliczeń własnego konta powiązanych z zamówieniem, w razie potrzeby przy obsłudze zwrotów i reklamacji |
| `allegro:api:profile:read` | odczyt danych własnego konta sprzedawcy (np. dane firmy podawane klientom w odpowiedziach) |

Aplikacja **nie** ma uprawnień do zapisu ofert, zamówień, przesyłek, ustawień sprzedaży ani płatności.

## Jakie dane przetwarzamy
Treść wiadomości od kupujących własnych kont oraz dane powiązanych zamówień, przesyłek i ofert, wyłącznie do obsługi
korespondencji z klientem. Dane są przechowywane na prywatnym serwerze sprzedawcy.
Treść wiadomości jest przekazywana do usługi modelu językowego (API Anthropic) wyłącznie w celu przygotowania
propozycji odpowiedzi dla pracownika. Każda propozycja podlega weryfikacji przez pracownika i jest wysyłana dopiero po jego ręcznym zatwierdzeniu
lub korekcie. Dane nie są sprzedawane, nie są udostępniane innym podmiotom i nie są używane
do innych celów niż obsługa własnych klientów.

## Zasady korzystania z API
- Każde zapytanie zawiera poprawny nagłówek `User-Agent`.
- Zapytania są rozłożone w czasie; przy odpowiedzi 429 aplikacja czeka zgodnie z `Retry-After`.
- Wiadomości wysyłane są wyłącznie w odpowiedzi na wiadomość klienta, po zatwierdzeniu przez pracownika.
- Aplikacja nie jest używana do zbierania danych innych sprzedawców ani do wysyłania wiadomości masowych.

## Zmiany
Numer wersji w nagłówku `User-Agent` może się zmieniać. Nazwa aplikacji pozostaje taka sama.
