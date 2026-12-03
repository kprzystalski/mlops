# Laboratorium MLOps: Label Studio + Jupyter Notebook + DVC

## Uruchomienie

Wymagania: Docker Engine lub Docker Desktop i Docker Compose v2.
W katalogu z `compose.yaml`:

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f label-studio
```

Ctrl+C kończy podgląd logów, nie zatrzymuje kontenerów.
Otwórz http://localhost:8888/tree?token=mlops-local-demo (Jupyter) oraz
http://localhost:8080 (Label Studio). Przy pierwszym uruchomieniu Label Studio
utwórz konto lokalne w interfejsie WWW. Inicjalizacja może potrwać.
W Jupyter otwórz `Label_Studio_DVC.ipynb` i wykonuj komórki po kolei.

Opcjonalnie skopiuj `.env.example` do `.env`, zmień token, porty lub tag obrazu.
Na Linuksie, jeśli UID/GID użytkownika jest inny niż 1000, ustaw `NB_UID` i
`NB_GID` w `.env` na wartości `id -u` oraz `id -g` i przebuduj obraz. Katalog
`workspace` musi być zapisywalny dla tego użytkownika. Nie uruchamiaj jako UID 0.
Na Macu/Windows z Docker Desktop zwykle nie trzeba zmieniać UID/GID.

## Komunikacja i dane

- Z przeglądarki: `http://localhost:8080` (Label Studio) i `http://localhost:8888` (Jupyter).
- Z kernela Python: `http://label-studio:8080` (DNS sieci Compose).
- `localhost` w kernelu oznacza sam kontener Jupyter, a nie Label Studio.
- `workspace/` to katalog lokalny, widoczny jako `/workspace` w kontenerze Jupyter.
- `workspace/demo-repo/` będzie repozytorium Git/DVC, a `workspace/dvc-storage/`
  lokalnym, odrębnym magazynem DVC (nie jest to zdalny serwer ani backup poza komputerem).
- `label-studio-data` to nazwany wolumen Docker na bazę i dane Label Studio.
  DVC nie śledzi automatycznie bazy Label Studio; śledzi wyeksportowany plik.

## Token API

W Label Studio: ikona użytkownika → Account & Settings → Personal Access Tokens.
Wygeneruj token i podaj go w komórce notebooka z `getpass`. Notebook wymienia
PAT na krótkotrwały token Bearer przez REST. Można też użyć Legacy Token, jeśli
włączono go w Organization → Settings → Access Token Settings. SDK obsługuje oba.
Nie wpisuj prawdziwego tokenu do kodu ani do repozytorium Git.

## Diagnostyka i zatrzymywanie

```bash
docker compose exec jupyter dvc --version
docker compose exec jupyter git --version
docker compose exec jupyter python -c "import requests; print(requests.get('http://label-studio:8080', timeout=10).status_code)"
docker compose logs -f jupyter
docker compose down
```

`docker compose down` zachowuje dane. `docker compose down -v` usuwa nazwany
wolumen Label Studio (utrata jego danych); pliki w `workspace` pozostają.
Jeśli port jest zajęty, zmień `JUPYTER_PORT` lub `LABEL_STUDIO_PORT` w `.env`.
Na Apple Silicon, jeśli obraz Label Studio dla ARM64 nie jest dostępny dla
wybranego tagu, można dodać `platform: linux/amd64` do usługi `label-studio`
(działa wolniej przy emulacji, jeśli Docker Desktop ją obsługuje).

## Zakres

Środowisko lokalne, edukacyjne, z portami ograniczonymi do 127.0.0.1.
Nie jest konfiguracją produkcyjną. Obraz Label Studio używa domyślnie `latest`, a zależności Python mają zakresy wersji, dlatego kolejne buildy mogą się różnić.
Aby zamrozić środowisko, wybierz konkretny tag/digest i przypnij wersje bibliotek.

Dokumentacja:
- https://labelstud.io/guide/install
- https://labelstud.io/guide/access_tokens
- https://labelstud.io/guide/export
- https://docs.docker.com/compose/how-tos/networking/
- https://dvc.org/doc/start