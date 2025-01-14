# Opis
Kluczowym elementem projektu są kontrolery, które pełnią rolę interfejsu komunikacyjnego pomiędzy klientem a serwerem. Odpowiadają one za obsługę żądań przychodzących od strony klienta oraz zwracanie odpowiedzi w zrozumiałej i spójnej formie. Odpowiedzi te mogą przyjmować różne postacie, takie jak:

* Informacja o powodzeniu lub niepowodzeniu operacji,
* Zwrócenie odpowiednich danych w formie DTO (Data Transfer Object), zgodnych z ustalonymi kontraktami API.
* Każdy kontroler opiera się na dedykowanym serwisie, który odpowiada za realizację logiki biznesowej projektu. Serwisy te są odpowiedzialne za przetwarzanie danych oraz operacje na bazie danych, co pozwala na wyraźne rozdzielenie warstw logiki biznesowej i prezentacji.

W celu zwiększenia modularności, testowalności i łatwości rozbudowy projektu, zastosowano wzorzec projektowy Dependency Injection (DI). Wstrzykiwanie zależności umożliwia:

* Uproszczenie zarządzania zależnościami między komponentami,
* Łatwą wymianę lub rozbudowę serwisów bez potrzeby ingerencji w kod kontrolerów,
* Wsparcie dla jednostkowego testowania poszczególnych modułów aplikacji.

# Kontrolery wraz z ich endpointami
1. AuthController
   * **POST** `api/auth/register` - Tworzy nowe konto użytkownika i zapisuje dane w bazie danych na podstawie przesłanego obiektu **RegisterDTO**.
   * **POST** `api/auth/login` - Generuje token JWT na podstawie danych logowania przesłanych w obiekcie **LoginDTO**.
   * **GET** `api/auth/refresh-token` - Odświeża istniejący token JWT i zwraca nowy, jeśli proces przebiegnie pomyślnie.