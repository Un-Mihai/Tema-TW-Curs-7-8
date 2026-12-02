# Student Directory

Exercitiu de aprofundare pentru cursurile 7 si 8 de Tehnologii Web, 2026-2027.

## Instalare si rulare

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Pe Windows PowerShell, activarea se face cu `.\.venv\Scripts\Activate.ps1`.

Aplicatia este disponibila la [http://127.0.0.1:8000/api/students/](http://127.0.0.1:8000/api/students/).

| Endpoint                    | Descriere                     |
| --------------------------- | ----------------------------- |
| GET `/api/students/`      | lista studentilor             |
| GET `/api/students/<id>/` | un student dupa identificator |
| GET `/api/health/`        | starea serviciului            |

## E1. Structura proiectului

| Fisier                 | Rol                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------ |
| `config/settings.py` | Configuratia proiectului: aplicatiile instalate, middleware, baza de date, setarile de securitate.           |
| `config/urls.py`     | Rutele principale. Cererile care incep cu `api/` sunt delegate aplicatiei `students` prin `include()`. |
| `students/urls.py`   | Rutele aplicatiei. Asociaza fiecare URL cu o functie din `views.py`.                                       |
| `students/views.py`  | Functiile care primesc cererea HTTP, aplica logica si returneaza raspunsul.                                  |
| `students/tests.py`  | Testele automate ale aplicatiei.                                                                             |

### Prelucrarea unei cereri HTTP

Exemplu pentru `GET /api/students/2/`:

1. Django primeste cererea si creeaza un obiect `HttpRequest`.
2. Cererea trece prin middleware-urile definite in `settings.py`.
3. In `config/urls.py`, prefixul `api/` se potriveste, iar restul adresei este trimis catre `students/urls.py`.
4. Ruta `students/<int:student_id>/` se potriveste, iar valoarea `2` este convertita in numar intreg.
5. Se apeleaza `student_detail(request, student_id=2)`.
6. Functia cauta studentul in lista `STUDENTS` si returneaza un `JsonResponse`, sau genereaza `Http404` daca nu il gaseste.
7. Raspunsul trece inapoi prin middleware si este trimis clientului.

## E3. Testare

Versiuni utilizate: Python 3.14.10, Django 5.2.20.

### Teste automate

```
$ python manage.py test students
Found 2 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
..
----------------------------------------------------------------------
Ran 2 tests in 0.002s

OK
Destroying test database for alias 'default'...
```

### Verificarea endpoint-urilor

```
$ curl -i http://127.0.0.1:8000/api/students/
HTTP/1.1 200 OK
Content-Type: application/json

{"items": [{"id": 1, "name": "Ana Popescu", "year": 3}, {"id": 2, "name": "Radu Ionescu", "year": 3}]}

$ curl -i http://127.0.0.1:8000/api/students/2/
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 2, "name": "Radu Ionescu", "year": 3}

$ curl -i http://127.0.0.1:8000/api/students/999/
HTTP/1.1 404 Not Found
Content-Type: text/html; charset=utf-8

$ curl -i http://127.0.0.1:8000/api/health/
HTTP/1.1 200 OK
Content-Type: application/json

{"status": "ok"}
```

Cererea POST a fost verificata cu Django Test Client (in `python manage.py shell`), deoarece o cerere POST trimisa cu curl este respinsa cu 403 de protectia CSRF:

```
>>> from django.test import Client, override_settings
>>> with override_settings(ALLOWED_HOSTS=["testserver"]):
...     response = Client().post("/api/students/")
...     print(response.status_code)
...
Method Not Allowed (POST): /api/students/
405
```

## E4. Intrebari

**a. De ce este utilizata metoda HTTP GET pentru obtinerea informatiilor despre studenti?**

GET este metoda destinata citirii unei resurse. Este sigura si idempotenta: nu modifica datele de pe server, iar repetarea cererii are acelasi efect.

**b. Care este diferenta dintre HttpResponse si JsonResponse in Django?**

`HttpResponse` este raspunsul general, in care continutul (text, HTML) este dat direct. `JsonResponse` este o subclasa a lui care transforma datele Python in JSON si seteaza automat `Content-Type: application/json`.

**c. Cum identifica Django functia care trebuie executata pentru un anumit URL?**

Django parcurge in ordine lista `urlpatterns`, pornind din `config/urls.py` si continuand in fisierele incluse. La prima ruta care se potriveste apeleaza functia asociata si ii transmite parametrii extrasi din URL. Daca nicio ruta nu se potriveste, returneaza 404.

**d. De ce este potrivit codul HTTP 404 atunci cand studentul solicitat nu exista?**

404 Not Found arata ca resursa ceruta nu exista. Cererea este corecta si serverul functioneaza, deci nu ar fi potrivite nici 200, nici o eroare 500.

## Declararea utilizarii instrumentelor de inteligenta artificiala

Am folosit Claude Code (Claude Sonnet 5.5, Anthropic) pentru verificarea implemenatrii si ajutor la redactarea acestui README.
