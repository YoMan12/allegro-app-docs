# ArtRepricer - dokumentacja aplikacji (Allegro REST API)

Aplikacja wewnętrzna, tworzona wyłącznie na potrzeby własnych kont sprzedawcy. Nie jest udostępniana innym sprzedawcom
ani nie świadczy usług osobom trzecim.

- **Nazwa aplikacji w panelu Allegro:** `Pobieranie cen sprzedaży i prowizji`
- **Właściciel:** `LIM s.c.`
- **Kontakt:** `yodeco@lim-czestochowa.com.pl`
- **Nagłówek User-Agent:** `Pobieranie-cen-sprzedaży-i-prowizji/1.0 (+https://github.com/YoMan12/allegro-app-docs/)`

## Do czego służy
Aplikacja pomaga prowadzić własną sprzedaż na Allegro: ustawia zakresy cen w regułach automatyzacji cen, sprawdza
prowizje, odczytuje zamówienia i wpłaty własnych kont na potrzeby ich rozliczeń oraz zarządza własnymi ofertami.
Działa na prywatnym serwerze sprzedawcy.

## Autoryzacja
- OAuth 2.0, **Device Flow** (aplikacja działa na serwerze, bez przeglądarki).
- Każde konto sprzedawcy autoryzuje aplikację samodzielnie, jednorazowo, po zalogowaniu na swoje konto Allegro.
- Tokeny (w tym refresh token) są przechowywane wyłącznie na prywatnym serwerze sprzedawcy, z ograniczonym dostępem.
  Nie są udostępniane, kopiowane do repozytoriów ani wysyłane osobom trzecim.

## Uprawnienia (scope) i uzasadnienie
> Lista powinna być zgodna z uprawnieniami zaznaczonymi w panelu aplikacji - przed publikacją sprawdzić.

| Uprawnienie | Po co |
|---|---|
| `allegro:api:sale:offers:read` | odczyt własnych ofert, ich parametrów, cen i reguł cenowych |
| `allegro:api:sale:offers:write` | ustawianie reguł automatyzacji cen oraz aktualizacja własnych ofert (np. czas wysyłki, dane ofert) |
| `allegro:api:sale:settings:read` | odczyt ustawień sprzedaży: dostępnych reguł cenowych, cenników dostawy, osób i producentów odpowiedzialnych |
| `allegro:api:orders:read` | odczyt zamówień własnego konta na potrzeby rozliczeń i kontroli |
| `allegro:api:payments:read` | odczyt historii płatności własnego konta (rozliczenia wpłat) |
| `allegro:api:billing:read` | odczyt opłat i prowizji własnego konta (rozliczenia) |

## Jakie dane przetwarzamy
Dane własnych ofert i zamówień naszych kont, wyłącznie do użytku wewnętrznego. Nie sprzedajemy ich, nie udostępniamy
innym podmiotom i nie używamy do innych celów niż prowadzenie własnej sprzedaży.

## Zasady korzystania z API
- Każde zapytanie zawiera poprawny nagłówek `User-Agent`.
- Zapytania są rozłożone w czasie; przy odpowiedzi 429 aplikacja czeka zgodnie z `Retry-After`.
- Aplikacja nie jest używana do zbierania danych innych sprzedawców.

## Zmiany
Numer wersji w nagłówku `User-Agent` może się zmieniać. Nazwa aplikacji pozostaje taka sama.
