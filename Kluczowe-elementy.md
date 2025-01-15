# Opis
<div align="justify">Kluczowym elementem projektu są kontrolery, które pełnią rolę interfejsu komunikacyjnego pomiędzy klientem a serwerem. Odpowiadają one za obsługę żądań przychodzących od strony klienta oraz zwracanie odpowiedzi w zrozumiałej i spójnej formie. Odpowiedzi te mogą przyjmować różne postacie, takie jak:</div>

* Informacja o powodzeniu lub niepowodzeniu operacji,
* Zwrócenie odpowiednich danych w formie DTO (Data Transfer Object), zgodnych z ustalonymi kontraktami API.
* Każdy kontroler opiera się na dedykowanym serwisie, który odpowiada za realizację logiki biznesowej projektu. Serwisy te są odpowiedzialne za przetwarzanie danych oraz operacje na bazie danych, co pozwala na wyraźne rozdzielenie warstw logiki biznesowej i prezentacji.

<div align="justify">W celu zwiększenia modularności, testowalności i łatwości rozbudowy projektu, zastosowano wzorzec projektowy Dependency Injection (DI). Wstrzykiwanie zależności umożliwia:</div>

* Uproszczenie zarządzania zależnościami między komponentami,
* Łatwą wymianę lub rozbudowę serwisów bez potrzeby ingerencji w kod kontrolerów,
* Wsparcie dla jednostkowego testowania poszczególnych modułów aplikacji.

# Kontrolery wraz z ich endpointami
1. AuthController
   * **POST** `api/auth/register` - Tworzy nowe konto użytkownika i zapisuje dane w bazie danych na podstawie przesłanego obiektu **RegisterDTO**.
   * **POST** `api/auth/login` - Generuje token JWT na podstawie danych logowania przesłanych w obiekcie **LoginDTO**.
   * **GET** `api/auth/refresh-token` - Odświeża istniejący token JWT i zwraca nowy, jeśli proces przebiegnie pomyślnie.
2. UserController
   * **PATCH** `api/user/update-nickname/{id}` - Aktualizuje pseudonim zalogowanego użytkownika na podstawie przesłanego obiektu **UpdateNicknameDTO** i identyfikatora użytkownika.
   * **PATCH** `api/user/update-email/{id}` - Aktualizuje adres e-mail zalogowanego użytkownika na podstawie przesłanego obiektu **UpdateEMailDTO** i identyfikatora użytkownika.
   * **PATCH** `api/user/update-password/{id}` - Zmienia hasło zalogowanego użytkownika na podstawie przesłanego obiektu **UpdatePasswordDTO** i identyfikatora użytkownika.
   * **PATCH** `api/user/update-pfp/{id}` - Dodaje lub aktualizuje zdjęcie profilowe zalogowanego użytkownika na podstawie przesłanego pliku i identyfikatora użytkownika.
   * **DELETE** `api/user/delete-pfp/{id}` - Usuwa zdjęcie profilowe zalogowanego użytkownika na podstawie identyfikatora użytkownika.
   * **GET** `api/user/{id}` - Pobiera dane określonego użytkownika w formacie **GetUserDTO** na podstawie identyfikatora użytkownika.
   * **GET** `api/user/{id}/profile-picture` - Pobiera zdjęcie profilowe określonego użytkownika na podstawie jego identyfikatora, zwracając plik lub brak danych.
3. ThreadController
   * **POST** `api/thread/create-thread` - Tworzy nowy wątek na podstawie przesłanego obiektu **CreateThreadDTO** i zapisuje go w bazie danych.
   * **PATCH** `api/thread/edit-thread/{threadId}` - Edytuje istniejący wątek na podstawie jego identyfikatora i przesłanego obiektu **EditThreadDTO**.
   * **POST** `api/thread/create-subthread/{parentThreadId}` - Tworzy podwątek powiązany z istniejącym wątkiem nadrzędnym, korzystając z obiektu **CreateSubthreadDTO**.
   * **PATCH ** `api/thread/delete-thread/{threadId}` - Usuwa wątek na podstawie jego identyfikatora.
   * **POST** `api/thread/like-dislike/{threadId}` - Zarządza polubieniami lub negatywnymi ocenami dla wskazanego wątku w zależności od przesłanej wartości (1 -> like, -1 -> dislike).
   * **POST** `api/thread/subscribe/{threadId}` - Zarządza subskrypcją wskazanego wątku dla zalogowanego użytkownika.
   * **GET** `api/thread/threads` - Pobiera listę wątków z bazy danych, obsługując paginację poprzez numer strony i rozmiar strony.
   * **GET** `api/thread/user-threads/{userId}` - Pobiera listę wątków utworzonych przez określonego użytkownika z obsługą paginacji.
   * **GET** `api/thread/most-disliked-threads` - Pobiera listę najbardziej nielubianych wątków z bazy danych z obsługą paginacji.
   * **GET** `api/thread/subscriptions` - Pobiera maksymalnie 15 zasubskrybowanych wątków z bazy danych dla zalogowanego użytkownika z opcją paginacji.
   * **GET** `api/thread/thread/{id}` - Pobiera główny wątek wraz z jego podwątkami na podstawie identyfikatora.
   * **GET** `api/thread/search` - Wyszukuje wątki na podstawie podanego słowa kluczowego z obsługą paginacji.
   * **GET** `api/thread/threads/{threadId}/images/{filePath}` - Pobiera obraz powiązany z określonym wątkiem na podstawie jego identyfikatora i ścieżki pliku.
4. AdminController
   * **POST** `api/admin/ban-user/{userId}` - Nakłada ban na użytkownika na podstawie jego identyfikatora i danych przesłanych w obiekcie **BanUserDTO**.
   * **PATCH** `api/admin/unban-user/{userId}` - Ręcznie usuwa bana z użytkownika na podstawie jego identyfikatora.
   * **GET** `api/admin/banned-users` - Pobiera listę maksymalnie 20 zbanowanych użytkowników z bazy danych z obsługą paginacji.
   * **POST** `api/admin/report-user/{userId}` - Tworzy raport dotyczący użytkownika na podstawie jego identyfikatora i podanego powodu.
   * **DELETE** `api/admin/delete-report/{reportId}` - Ręcznie usuwa zgłoszenie z bazy danych na podstawie identyfikatora raportu.
   * **GET** `api/admin/reported-users` - Pobiera listę maksymalnie 20 zgłoszonych użytkowników z bazy danych z obsługą paginacji.