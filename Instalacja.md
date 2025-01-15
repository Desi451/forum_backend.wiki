W celu zainstalowania backendu projektu skorzystaj z poniższej komendy w celu sklonowania projektu lub wykorzystaj w tym celu aktualnie używane przez Ciebie środowisko:
```
$ git clone https://github.com/Desi451/forum_backend.git
```

Następnie w <b>Package Manager Console</b>, w środowisku <b>Microsoft Visual studio</b> należy wprowadzić poniższe komendy,
utworzenie migracji:
```
Add-Migration InitialCreate
```

oraz utworzenie bazy danych, bądź jej zaktualizowanie:
```
Update-Database
```

W przypadku korzystania z innego środowiska lub jakich kolwiek problemów zaleca się skorzystania z oficjalnej dokumentacji: [Migrations Overview](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=vs)