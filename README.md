# Konteneryzacja Docker
 
Przykłady do prezentacji z przedmiotu „Zastosowanie informatyki”.
 
Autor: Viktoriia Kaspryk, nr albumu 173635
 
## Wymagania
 
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (zawiera Docker Compose)
- wolny port 8080
 
Przed uruchomieniem przykładów należy włączyć Docker Desktop.
 
## Struktura repozytorium
 
```
.
├── README.md
├── testDocker/
│   ├── app.js          # prosta aplikacja Node.js
│   └── Dockerfile      # instrukcja budowania obrazu
└── testCompose/
    └── compose.yaml    # PostgreSQL + Adminer
```
 
Wszystkie polecenia zaczynają się w głównym folderze repozytorium.
 
## Przykład - gotowy obraz nginx
 
Przykład nie wymaga żadnych plików.
 
```bash
docker run -d --name demo -p 8080:80 nginx
```
 
Strona powitalna nginx: http://localhost:8080
 
Zatrzymanie i usunięcie kontenera (zwalnia port 8080):
 
```bash
docker rm -f demo
```
 
## Przykład - własny obraz (Dockerfile)
 
```bash
cd testDocker
docker build -t test-docker .
docker run --rm test-docker
```
 
Oczekiwany wynik:
 
```
Test docker!
```
 
Wyświetlenie warstw obrazu:
 
```bash
docker image history test-docker
```
 
Powrót do głównego folderu:
 
```bash
cd ..
```
 
## Przykład - Docker Compose
 
Projekt uruchamia bazę danych PostgreSQL oraz Adminera, czyli narzędzie do obsługi bazy w przeglądarce.
 
- **Trwałość danych:** wolumen `db-data` przechowuje dane bazy poza kontenerem.
- **Sieć:** obie usługi należą do własnej sieci `app-net`.
- **Healthcheck:** polecenie `pg_isready` sprawdza gotowość bazy, a Adminer uruchamia się dopiero, gdy baza ma status `healthy`.
 
### Uruchomienie
 
```bash
cd testCompose
docker compose up -d
docker compose ps
```
 
Adminer: http://localhost:8080
 
| Pole     | Wartość    |
|----------|------------|
| System   | PostgreSQL |
| Server   | db         |
| Username | postgres   |
| Password | haslo123   |
| Database | postgres   |
 
Hasło służy wyłącznie do celów demonstracyjnych.
 
### Test trwałości danych
 
```bash
docker compose exec db psql -U postgres -c "CREATE TABLE studenci (id int, imie text);"
docker compose exec db psql -U postgres -c "INSERT INTO studenci VALUES (1, 'Viktoriia');"
docker compose down
docker compose up -d
docker compose exec db psql -U postgres -c "SELECT * FROM studenci;"
```
 
Po ponownym uruchomieniu kontenerów zapisany wiersz jest nadal dostępny.
 
### Zatrzymanie
 
Usunięcie kontenerów i sieci, dane zostają:
 
```bash
docker compose down
```
 
Usunięcie także wolumenu z danymi:
 
```bash
docker compose down -v
```
 