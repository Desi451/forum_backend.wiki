Aby zainstalować backend projektu, możesz sklonować repozytorium za pomocą poniższej komendy lub skorzystać z narzędzi dostępnych w używanym przez Ciebie środowisku:
```
$ git clone https://github.com/Desi451/forum_backend.git
```

Następnie w <b>Package Manager Console</b> w środowisku <b>Microsoft Visual Studio</b> należy wykonać poniższe polecenia, aby utworzyć migracje:
```
Add-Migration InitialCreate
```

Aby utworzyć bazę danych lub zaktualizować jej strukturę, należy wprowadzić następujące polecenia:
```
Update-Database
```

W przypadku korzystania z innego środowiska lub napotkania jakichkolwiek problemów, zaleca się zapoznanie z oficjalną dokumentacją: [Migrations Overview](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=vs)