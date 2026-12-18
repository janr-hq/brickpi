# Audyt pod refaktor

Stan: `develop` @ `21fde45`. Audyt tylko do odczytu, kod się nie zmienił. Dokument roboczy, nie do scalenia.

## Wniosek

Zbędnego kodu jest mało. W Pythonie to jedna martwa funkcja, dwa martwe parametry i kilka martwych
linii (razem około 8 linii). Do tego dochodzi jedna nieaktualna sekcja dokumentacji (18 linii).
Większe pozycje to dane w repo i duplikaty, a o nich decyduje właściciel (tabela B).

## Zakres i metoda

Kod wykonywalny to `simulation/power/` (Python, netlisty i biblioteka SPICE), `scripts/`, CI
i pliki konfiguracyjne. Katalogi `driver/`, `firmware/` i `robot/` zawierają tylko README z planami.

| Narzędzie | Wynik |
| --- | --- |
| `ruff 0.17.8` (`F,ERA,ARG,B,PIE,RET,SIM,PL`) | brak F401, F841 i ERA001; dwa ARG001; reszta to uwagi stylistyczne |
| `vulture 2.16` (`--min-confidence 0`) | `label_end`, `color_idx`, `isat_tag` |
| `deptry 0.25.1` | **nie zadziałał**: repo nie ma `pyproject.toml` ani `requirements.txt`; zależności sprawdzone ręcznie |
| `coverage 7.18.0` na przebiegu jak w CI (3 przebiegi `run.py`, potem `check.py`) | `check.py` 89 %, `run.py` 36 %, 13/13 kontroli przeszło |
| `git grep`, `git log -S` | dowody w tabelach |
| `scripts/check-repo.sh` | OK przed dodaniem tego pliku |

Czego audyt **nie** obejmuje:

- Nie uruchomiono pełnych 58 przypadków ani generowania raportu (`report_*`).
- Nie uruchomiono ERC/DRC (brak `kicad-cli`). Schematów i PCB nie sprawdzano pod kątem nieużywanych
  symboli. Trzy arkusze podrzędne są podpięte w schemacie głównym.
- Modelu FreeCAD (2,9 MB) nie otwierano.

Niskie pokrycie `run.py` **nie** dowodzi martwego kodu. Funkcje `report_*` są osiągalne z `main()`,
ale CI uruchamia tylko `--no-report`.

## A. Niskie ryzyko

| # | Co | Plik:linie | Ile linii | Dowód nieużycia | Ryzyko | Zysk / koszt |
| --- | --- | --- | --- | --- | --- | --- |
| A1 | Funkcja `label_end` (z parametrem `color_idx`) | `simulation/power/run.py:187-190` | 4 | vulture, ruff ARG001; `git grep label_end` znajduje tylko definicję; `git log -S label_end` pokazuje tylko commit dodający (#2) | brak | mały / minuty |
| A2 | Parametr `isat_tag` | `simulation/power/run.py:195` | 0 (fragment linii) | ruff ARG001; żadne z 5 wywołań `analyse_sweep` go nie podaje | brak | mały / minuty |
| A3 | Gałąź `if prefix.startswith("01_lmL10")` | `simulation/power/run.py:211-212` | 2 | ustawia `dcr = LM_DCR`, a `dcr` ma już tę wartość, bo prefiks `01_lmL10` występuje tylko z `kind="lm"` (linia 234) | brak | czytelność / minuty |
| A4 | Drugie `RES.mkdir(exist_ok=True)` | `simulation/power/run.py:560` | 1 | `write_csv` (linia 148) tworzy katalog przed każdym zapisem, także przed pierwszym `savefig` | brak | mały / minuty |
| A5 | Nieaktualna sekcja „CI” | `docs/SIMULATION.md:92-109` | 18 | mówi, że symulacje nie są częścią CI; `.github/workflows/ci.yml:37-52` ma job `simulation`, a linie 76-77 tego samego dokumentu to potwierdzają | brak | usuwa sprzeczność / minuty |
| A6 | `matplotlib` w jobie dymnym CI i w nagłówku `check.py` | `.github/workflows/ci.yml:45`, `simulation/power/check.py:4` | 0 (dwa fragmenty linii) | import jest tylko w `plt_setup()` (`run.py:170-184`); pokrycie: linie 171-184 niewykonane, `check.py` przeszedł 13/13 bez nich | niskie: trzeba przywrócić, gdy CI zacznie generować wykresy | krótsza instalacja w CI (nie mierzono) / minuty |
| A7 | Wzorce już objęte przez szersze | `.gitignore:5,6,9,39` | 4 | `*.kicad_sch-bak` i `*.kicad_pcb-bak` mieszczą się w `*-bak`, `~*.lck` w `*.lck`, `.env` w `*.env` | niskie: `.env` to linia ochronna, można ją zostawić dla czytelności | znikomy / minuty |

## B. Wymaga decyzji właściciela

| # | Co | Plik:linie | Ile | Dowód | Ryzyko | Pytanie |
| --- | --- | --- | --- | --- | --- | --- |
| B1 | Przebiegi czasowe w CSV | `simulation/power/results/*_waveforms.csv`, zapis w `run.py:427-440` | 3 pliki, 10 503 linie, 504 KiB; 14 linii kodu | żaden kod ich nie czyta; `RESULTS.md:107` wymienia je z nazwy wzorca | tracimy surowe dane do wglądu bez uruchamiania ngspice | Trzymać w repo czy tylko w `out/`? |
| B2 | Warstwa `out/tables.md` | `run.py:156-160`, `561-568` i `return` w każdym `report_*` | około 25 linii | jedyny odbiorca to człowiek; plik jest w ignorowanym `out/`; tabele w `RESULTS.md` są utrzymywane osobno | jeśli ktoś przekleja te tabele do `RESULTS.md`, straci pomoc | Czy ktoś z tego korzysta? |
| B3 | Sygnały zapisywane, a nieczytane | `cir/03_load_step.cir:57-58`, `cir/04_improved_step.cir:50-51` (`i(vi_in)`, `i(v.xm2.vim)`); `cir/05_battery.cir:27,50-51` (`v(out)`, `v(tj)`, `Rtj`) | kilka linii | `run.py` i `check.py` nie czytają tych kolumn w tych przypadkach | mogą służyć do ręcznej analizy; zmiana netlisty unieważnia cache | Zostawić do diagnostyki? |
| B4 | Powtórzone bloki SPICE | obciążenia 3V3/9V: `cir/03:38-41`, `cir/04_improved:31-34`, `cir/05:33-36`; obciążenie Pi: `02_ptc:17`, `03:47`, `04_improved:39`, `05:40`; `LIION_PACK` i `NIMH_PACK` w `models/brickpi_power.lib` | około 30 linii | porównanie plików: te same elementy, różne węzły i parametry | średnie: inna kolejność węzłów może zmienić wyniki; netlisty przestają być czytelne osobno | Warto wydzielić `.subckt`? |
| B5 | Te same stałe w kilku miejscach | `run.py:35-37` (TSW, FSW, PDRV, DCR); domyślne w `brickpi_power.lib`; `.param` w `cir/01:9`, `cir/03:8`, `cir/05:20`, `cir/04_syncbuck:7` | kilka linii | np. DCR 0,12 jest w `run.py`, trzech netlistach i bibliotece | dziś zgodne; po zmianie tylko w netliście `run.py` policzy złe straty | Jedno źródło parametrów? |
| B6 | Ta sama treść w trzech dokumentach | `docs/POWER.md`, `docs/SIMULATION.md`, `simulation/RESULTS.md` | dziesiątki linii | wnioski o D15, F1, LM2576 i bateriach są w `POWER.md` i `RESULTS.md`; `POWER.md` powstał przed symulacją i podaje starsze szacunki (np. strata D15 1–1,5 W, symulacja: 1,65 W przy 3 A) | usunięcie z `POWER.md` usuwa też obserwacje z pomiarów (kamera termiczna) | Który dokument jest źródłem liczb? |
| B7 | Dwa mechanizmy changelogu | `CHANGELOG.md`, `changelog.d/` | 2 fragmenty | `CLAUDE.md:11` wymaga wpisu w `CHANGELOG.md`; #3 i #4 dodały fragmenty w `changelog.d/`; repo nie ma skryptu, który je scala. Dodatkowo sekcja „Changed” w `[Unreleased]` opisuje poprawki treści, która nie była jeszcze wydana | wpisy mogą zginąć przy wydaniu | Który mechanizm zostaje? |
| B8 | Instrukcja modeli producentów | `simulation/power/vendor/README.md`, `simulation/.gitignore:3-5` | 26 linii | żadna netlista nie dołącza plików z `vendor/`; linki oznaczone jako niezweryfikowane | ignorowanie `vendor/*` chroni przed publikacją modeli na obcej licencji | Czy planujesz porównanie z modelami producentów? |

## Wygląda na zbędne, ale jest potrzebne

- `scripts/check-repo.sh` obok gitleaks i `.gitignore`: łapie zakazane nazwy, duże pliki i materiały
  prywatne, czego gitleaks nie robi. `CLAUDE.md:13` i CI go wymagają.
- Wpisy „sandbox artefacts” w `.gitignore:59-70`: chronią przed dodaniem plików agenta do publicznego repo.
- Wzorce w `.gitattributes` i `.gitignore` dla plików, których jeszcze nie ma (STL, ELF, Rust,
  biblioteki KiCad): działają zapobiegawczo.
- `simulation/power/run.sh`: sprawdza obecność ngspice i wybiera `uv` lub `python3`. Woła go CI
  (`ci.yml:49`, z `NO_UV=1`).
- Flagi `--only`, `--no-report` (CI), `--force`, `--jobs` (użycie ręczne) i argumenty `check.py`.
- `.ic v(soc)=1` w `cir/05_battery.cir:42` obok `SOC0=1`: `.tran` w tym pliku nie ma `uic`.
- `Rtj tj 0 1` w `cir/05_battery.cir:27`: dopóki `wrdata` zapisuje `v(tj)`, gałąź bez PTC musi mieć
  ten węzeł (usuwać tylko razem z B3).
- Modele pomocnicze `DCLAMP`, `DBODY`, `DZ10` i funkcje `vsat_lm`, `vd_sbr`: używane wewnątrz
  biblioteki. Wszystkie `.subckt` mają co najmniej jedno wywołanie w `cir/`.
- README w `driver/`, `firmware/`, `robot/`: opisują plan, linkuje je główne `README.md`.
- `hq-project.toml`: czyta go dashboard spoza repo.
- `hardware/brickpi3/ibom.config.ini`: czyta go wtyczka InteractiveHtmlBom (`hardware/README.md:47`).
- `continue-on-error` przy ERC/DRC w CI: celowe, z komentarzem TODO, do czasu naprawy ustaleń.

## Proponowane małe PR-y

1. `chore(simulation): remove dead code in run.py` – A1–A4. Weryfikacja: pełne `run.sh` przed
   i po na tej samej maszynie, potem porównanie CSV. CI tej części nie sprawdza.
2. `docs: drop stale CI section in SIMULATION.md` – A5.
3. `ci: drop matplotlib from the simulation smoke job` – A6 i opcjonalnie A7. Zmiana w workflow
   to ścieżka chroniona, więc push może wymagać zgody właściciela.
4. `chore(simulation): stop committing derived outputs` – B1 i B2, po decyzji.
5. `refactor(simulation): single source for power-stage parameters` – B5 i ewentualnie B4, po
   decyzji. Weryfikacja: `check.py` i porównanie wszystkich CSV.
