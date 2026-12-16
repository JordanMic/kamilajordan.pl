---
project: "kamilajordan.pl"
context_type: greenfield
created: 2026-12-15
updated: 2026-12-17
product_type: web-app
target_scale:
  users: medium
  qps: low
  data_volume: large   # zdjęcia i filmy w oryginalnej jakości + materiały fotografa
timeline_budget:
  mvp_weeks: 36
  hard_deadline: 2027-09-18
  after_hours_only: true
checkpoint:
  current_phase: 8
  phases_completed: [1, 2, 3, 4, 5, 6, 7]
  gray_areas_resolved:
    - topic: "context type"
      decision: "greenfield — no existing system"
    - topic: "primary persona"
      decision: "gość weselny; para młoda i admin jako persony drugorzędne"
    - topic: "core value"
      decision: "zaangażowanie gości + droga do miejsca przy stole (zdjęcia/filmy i pamiątka — ważne, ale nie rdzeń)"
    - topic: "risks taken seriously"
      decision: "gra odciąga od zabawy; słaby internet na sali"
    - topic: "MVP scope & timeline"
      decision: "full scope at once, 36 weeks, hard deadline 2027-09-18 — cost acknowledged"
    - topic: "access model"
      decision: "2 role: gość (konto na parę/osobę, kod) + admin (login/hasło, wielu); galeria tylko z kodem + uniwersalny kod galerii; plan stołów = publiczna wyszukiwarka po nazwisku w oknie czasowym; wyniki (podium) tylko dla gości z kodem po publikacji przez admina"
    - topic: "verification"
      decision: "automatyczna weryfikacja zdjęć; po 3 odrzuconych próbach zadanie zalicza się samo; brak ręcznego zatwierdzania przez admina"
    - topic: "multi-device lock"
      decision: "zadanie otwarte na jednym urządzeniu blokuje się na pozostałych; blokada wygasa po 5 min bez aktywności"
    - topic: "gallery retention"
      decision: "bezterminowo, dopóki admin jej nie wyłączy"
    - topic: "bride & groom role"
      decision: "para młoda nie gra; przygotowuje zadania i odbiera materiały z jednego z kont admina; pary gości grają wspólnie na jednym koncie"
    - topic: "gallery publication"
      decision: "galeria publikowana ręcznie przez admina po przejrzeniu i wybraniu materiałów; nigdy automatycznie"
    - topic: "engagement threshold"
      decision: "≥ 50% kont gości wykonuje co najmniej jedno zadanie"
  frs_drafted: 23
  quality_check_status: accepted
---

# Shape Notes

## Seed idea

Source: `notes/idea.md` (verbatim seed kept there).

## Vision & Problem Statement

To nie jest naprawa problemu, tylko urozmaicenie wesela dodatkową atrakcją. Bez takiej aplikacji wesele przebiega standardowo: para młoda dostaje zdjęcia dopiero po obróbce przez fotografa, a goście szukają swojego miejsca na planie stołów przy wejściu. Łatwo go źle odczytać i trzeba do niego wracać.

Aplikacja angażuje gości grą z zadaniami w trakcie wesela, a przy okazji para dostaje mnóstwo zdjęć i filmów z perspektywy gości. Gość widzi też na telefonie swoje miejsce przy stole na planie sali. Kluczowe wartości, bez których projekt traci sens: **zaangażowanie gości** oraz **droga do miejsca przy stole**. Zdjęcia/filmy i pamiątka po weselu są ważne, ale nie są rdzeniem.

Skala: aplikacja jest na jedno wesele (kilkudziesięciu do stu gości). Kiedyś może zostać udostępniona innym parom, ale nie w MVP.

Ryzyka traktowane poważnie: gra może odciągać gości od zabawy (siedzenie w telefonach, przeszkadzanie w punktach programu); słaby internet na sali może blokować wysyłanie zdjęć i filmów.

## User & Persona

### Primary persona — gość weselny

Uczestnik wesela ze smartfonem. Sięga po aplikację przy wejściu na salę (szuka swojego miejsca przy stole) i w trakcie imprezy (loguje się swoim kodem i wykonuje kolejne zadania w grze).

### Secondary persona

- **Para młoda** — nie bierze udziału w grze (będzie mocno zaangażowana w samą uroczystość). Przed weselem przygotowuje zadania na jednym z kont admina; po uroczystości jest odbiorcą zdjęć i filmów przez to konto admina.
- **Administrator / prowadzący grę** — przygotowuje zadania przed weselem i nadzoruje grę w trakcie. Administratorów może być kilku (jedno z kont należy do pary młodej).

Goście, którzy przychodzą razem jako para, wykonują zadania wspólnie jako para (jedno konto, jeden wynik), a nie osobno.

## Success Criteria

### Primary
- Na weselu 2027-09-18 przebieg MVP działa od początku do końca: gość znajduje swoje miejsce, loguje się kodem, dostaje zadania automatycznie po starcie gry, wysyła zdjęcie, dostaje punkty i odblokowuje kolejne zadanie.

### Secondary
- ≥ 50% kont gości wykonuje co najmniej jedno zadanie.
- Goście znajdują swój stół z telefonu bez wracania do planu przy wejściu.
- Po weselu goście z kodem widzą wyniki gry (podium) opublikowane przez admina.

### Guardrails
- Gra nie przeszkadza w weselu — zadania nie kolidują z punktami programu (pierwszy taniec, oczepiny itp.).
- Słaby internet na sali nie gubi wysłanych zdjęć, filmów ani punktów.
- Zdjęcia i nazwiska gości nie są dostępne dla osób spoza wesela.
- Punkty są liczone uczciwie — za to samo zadanie nie da się dostać punktów dwa razy (np. z dwóch telefonów jednego konta).

## User Stories

### US-01: Gość wykonuje pierwsze zadanie w grze

- **Given** gość z przypisanym kodem i gra, która wystartowała automatycznie o ustalonej godzinie
- **When** gość loguje się kodem, robi zdjęcie do pierwszego zadania głównego i je wysyła
- **Then** gość dostaje punkty za zadanie i widzi następne zadanie główne (nie wcześniej niż o jego ustalonej godzinie)

#### Acceptance Criteria
- Przed startem gry gość widzi instrukcję gry, ale nie widzi zadań.
- Punkty za zadanie są przyznawane raz na konto, nawet jeśli para gości korzysta z dwóch telefonów.
- Przy słabym internecie wysłane zdjęcie nie ginie.
- Jeśli weryfikacja odrzuci zdjęcie, gość może spróbować ponownie; po 3 odrzuconych próbach zadanie zalicza się samo.

## Functional Requirements

### Plan stołów
- FR-001: Gość może wyszukać swoje miejsce po imieniu i nazwisku (wyszukiwanie toleruje literówki i brak polskich znaków) i zobaczyć je na planie sali z zaznaczonym stołem i miejscem. Priority: must-have
  > Socrates: Counter-argument considered: "literówki, polskie znaki, zdrobnienia — wyszukiwanie zawiedzie przy wejściu". Resolution: kept; literówki trzeba rozwiązać. Zgadywanie nazwisk przez obcych w oknie dostępności nie jest problemem — osoby spoza wesela nie będą zainteresowane.
- FR-002: Admin może ustawić okno czasowe (start i koniec), w którym działa wyszukiwarka miejsc — niezależnie od okna gry. Priority: must-have
  > Socrates: Counter-argument considered: "wystarczy wyłączyć razem z końcem gry / stała data". Resolution: revised; okno wyszukiwarki ustawiane osobno od okna gry. Miejsca można sprawdzić przed startem gry i po jej końcu — w praktyce przez czas wesela i poprawin — a gra trwa tylko w trakcie wesela.

### Konta i logowanie
- FR-003: Gość może zalogować się, skanując lub wpisując swój kod. Priority: must-have
  > Socrates: Counter-argument considered: "goście zgubią kody — bez kodu gość nie gra". Resolution: kept; admin musi móc szybko odnaleźć i przekazać kod gościowi na sali (dopisane do FR-006).
- FR-004: Para gości może korzystać z jednego konta na kilku urządzeniach jednocześnie; zadanie otwarte na jednym urządzeniu jest zablokowane na pozostałych. Priority: must-have
  > Socrates: Counter-argument considered: "konflikt — oboje jednocześnie wysyłają dwa różne zdjęcia do jednego zadania". Resolution: revised; zadanie blokuje się przy otwarciu na jednym urządzeniu; blokada wygasa po 5 min bez aktywności.
- FR-005: Admin może zalogować się loginem i hasłem i odzyskać dostęp, jeśli zapomni hasła (także w dniu wesela). Priority: must-have
  > Socrates: Counter-argument considered: "zapomniane hasło w dniu wesela — admin traci dostęp w trakcie imprezy". Resolution: revised; potrzebne odzyskiwanie dostępu (sposób do ustalenia downstream).
- FR-006: Admin może zaimportować listę gości z pliku i dodawać gości ręcznie (osoba albo para), łatwo edytować konta i przypisane miejsca także w dniu wesela, generować kody (w tym QR), eksportować je do druku oraz szybko odnaleźć kod gościa, który go zgubił. Priority: must-have
  > Socrates: Counter-arguments considered: "ręczne wpisywanie 100+ gości", "zmiany w ostatniej chwili", "dostarczenie kodów gościom". Resolution: revised; wszystkie trzy uznane — import z pliku + ręczne dodawanie, łatwa edycja w dniu wesela, eksport kodów do druku.

### Gra — gość
- FR-007: Gość może przeczytać krótką instrukcję gry: czym jest gra, jak przebiega i jak liczone są punkty. Priority: must-have
  > Socrates: Counter-argument considered: "nikt nie czyta instrukcji". Resolution: revised; instrukcja ma być krótka — ściana tekstu nie zostanie przeczytana.
- FR-008: Gość dostaje kolejne zadanie główne po wykonaniu poprzedniego, ale nie wcześniej niż o godzinie ustalonej przez admina dla tego zadania; zadania oznaczone przez admina jako możliwe do pominięcia gość może pominąć. Priority: must-have
  > Socrates: Counter-arguments considered: "zablokowany gość — zadanie niewykonalne", "szybcy kończą za wcześnie". Resolution: revised; pomijać można tylko zadania wskazane przez admina (te, które mogą zostać zablokowane); kolejne zadanie pojawia się po wykonaniu poprzedniego i dodatkowo nie wcześniej niż o ustalonej godzinie.
- FR-009: Gość widzi zadania poboczne dostępne tylko w określonym czasie (np. zdjęcie tortu). Priority: must-have
  > Socrates: Counter-argument considered: "zadanie czasowe koliduje z programem — odciąga od samego momentu (guardrail)". Resolution: uznany; admin ręcznie ustawia okna zadań pobocznych tak, by omijały punkty programu — aplikacja nie zna programu wesela.
- FR-010: Gość może wykonać zadanie każdego typu: zdjęcie, film, odpowiedź tekstowa, pytanie zamknięte, udanie się w miejsce, zeskanowanie kodu, wpisanie kodu. Priority: must-have
  > Socrates: Counter-argument considered: "filmy przy słabym internecie — wysyłanie dużych plików będzie zawodne". Resolution: revised; maksymalną długość filmu admin ustala osobno dla każdego zadania (FR-012).
- FR-011: Gość dostaje punkty za każde wykonane zadanie; zdjęcia są weryfikowane automatycznie, bez ręcznego zatwierdzania przez admina; równa liczba punktów = to samo miejsce w tabeli. Priority: must-have
  > Socrates: Counter-argument considered: "oszukiwanie losowym zdjęciem". Resolution: revised; automatyczna weryfikacja zgodności zdjęcia z zadaniem (pomysł użytkownika: AI — patrz Forward: tech-stack); po 3 odrzuconych próbach zadanie zalicza się samo; admin nie zatwierdza zdjęć do punktacji ani w trakcie, ani po imprezie (ręczny przegląd galerii przed publikacją — FR-020 — nie wpływa na punkty). Remisy dzielą miejsce — liczy się dobra zabawa, nie wielka rywalizacja.

### Gra — admin
- FR-012: Admin może przygotować zadania przed weselem (typ, treść, punkty, kolejność, okno czasowe, maksymalna długość filmu), zobaczyć podgląd zadania tak, jak widzi je gość, oraz importować lub kopiować zadania; goście nie widzą zadań przed startem gry. Priority: must-have
  > Socrates: Counter-arguments considered: "brak podglądu widoku gościa", "zadania wyciekną przed startem", "pisanie dziesiątek zadań to dużo pracy". Resolution: revised; wszystkie trzy uznane — podgląd, ukrycie zadań przed startem, import/kopiowanie zadań.
- FR-013: Admin może przygotować przed weselem albo dodać na żywo wyjątkowe zadanie poboczne dla wybranego gościa (np. dla świadka, którego nie widać na sali) i oznaczyć, że nie liczy się do punktacji. Priority: must-have
  > Socrates: Counter-arguments considered: "wystarczą zadania na żywo", "wyjątki psują równość punktacji", "komplikują kolejkę zadań głównych". Resolution: revised; wyjątki to wyłącznie zadania poboczne (nie główne), opcjonalnie poza punktacją; nadal nice-to-have. Doprecyzowanie użytkownika (2026-12-17): zmienione na must-have — wchodzi do pełnego zakresu MVP.
- FR-014: Admin może dodać zadanie poboczne na żywo w trakcie imprezy, zobaczyć jego podgląd przed publikacją oraz poprawić lub wycofać je po publikacji. Priority: must-have
  > Socrates: Counter-argument considered: "błąd na żywo bez testu — literówka lub złe punkty trafiają od razu do wszystkich gości". Resolution: revised; podgląd przed publikacją + poprawa/wycofanie po publikacji.
- FR-015: Admin może ustawić godziny, w których gra sama startuje i się kończy, a w trakcie wesela łatwo przesunąć godziny gry i zadań oraz przedłużyć grę. Priority: must-have
  > Socrates: Counter-arguments considered: "program wesela się przesuwa", "start w złym momencie (przemowa, pierwszy taniec)", "gra kończy się za wcześnie". Resolution: revised; wszystkie trzy uznane — łatwe przesuwanie godzin gry i zadań w trakcie oraz przedłużanie gry.
- FR-016: Admin może ręcznie wystartować, zatrzymać, zresetować i zakończyć grę; reset jest bardzo trudny do wykonania przez pomyłkę. Priority: must-have
  > Socrates: Counter-argument considered: "przypadkowy reset w trakcie wesela kasuje wszystkie punkty i zdjęcia". Resolution: revised; reset musi być zabezpieczony przed pomyłką.
- FR-017: Admin widzi na żywo przebieg gry i tablicę wyników (m.in. czy goście biorą udział); pozostali nie widzą rankingu w trakcie gry. Priority: must-have
  > Socrates: Counter-arguments considered: "tablica na ekranie sali", "goście chcą widzieć ranking w trakcie". Resolution: revised; ranking w trakcie gry tylko dla admina. Wyniki pokazuje pozostałym admin ręcznie, jednym kliknięciem — automatyczne pokazanie po zakończeniu gry nie wchodzi w grę, żeby nie zepsuć efektu ogłoszenia w jednym momencie (zob. FR-022).
- FR-018: Admin może przeprowadzić testową rozgrywkę, która nie wpływa na prawdziwą grę: z wieloma kontami testowymi, z przyspieszeniem lub ręcznym przesuwaniem czasu, a dane testowe nie trafiają do prawdziwej galerii ani rankingu. Priority: must-have
  > Socrates: Counter-arguments considered: "nie da się czekać godzinami", "dane testowe się mieszają", "potrzeba wielu kont testowych". Resolution: revised; wszystkie trzy uznane.

### Strona i po weselu
- FR-019: Odwiedzający widzi stronę główną z dużym zdjęciem pary młodej. Priority: must-have
  > Socrates: Counter-arguments considered: "strona zmienia się w czasie", "duże zdjęcie wolno się ładuje przy słabym internecie", "przed weselem pusta". Resolution: kept; stands as written.
- FR-020: Gość z kodem (swoim albo uniwersalnym) może przeglądać galerię zdjęć i filmów po weselu, ale dopiero po tym, jak admin ręcznie ją opublikuje; przed publikacją admin przegląda materiały i sam decyduje, co usunąć lub ukryć, a co zostaje (galeria nigdy nie publikuje się automatycznie); po publikacji admin nadal może ukryć lub usunąć dowolny materiał; admin (w tym para młoda na swoim koncie admina) może pobrać wszystkie materiały naraz. Priority: must-have
  > Socrates: Counter-arguments considered: "kompromitujące zdjęcia bez moderacji", "para chce mieć wszystkie pliki u siebie". Resolution: revised; oba uznane — admin ukrywa/usuwa materiały, para młoda pobiera całość z konta admina. Doprecyzowanie użytkownika (2026-12-16): galeria udostępniana gościom dopiero po ręcznym przeglądzie i publikacji przez admina.
- FR-021: Admin może wygenerować uniwersalny kod do galerii, zmienić go lub wyłączyć; kod uniwersalny daje dostęp wyłącznie do galerii (bez gry i panelu gościa). Priority: must-have
  > Socrates: Counter-arguments considered: "kod wycieknie do obcych", "kod uniwersalny nie może dawać dostępu do gry". Resolution: revised; oba uznane.
- FR-022: Gość z kodem widzi podium gry (bez pełnego rankingu) po tym, jak admin ręcznie opublikuje wyniki. Priority: must-have
  > Socrates: Counter-arguments considered: "nazwiska publicznie w sieci", "ostatnie miejsca są przykre", "wyniki tylko dla gości". Resolution: revised; wyniki tylko dla gości (już nie publiczne), pokazywane jako podium.
- FR-023: Admin może dodać do galerii zdjęcia i filmy spoza gry (od fotografa, kamerzysty i inne), oddzielone od materiałów gości. Priority: must-have
  > Socrates: Counter-arguments considered: "ogromna ilość danych", "wystarczy link do galerii fotografa", "mieszanie z materiałami gości". Resolution: revised; materiały profesjonalne odizolowane od materiałów gości. Ilość danych uznana jako ryzyko, ale wszystko ma być w jednym miejscu — na stronie, nie w kilku aplikacjach.

## Non-Functional Requirements

- Gość widzi reakcję na każdą swoją akcję w < 1 s oraz ciągły widoczny postęp przy operacjach trwających dłużej (np. wysyłka filmu).
- Zdjęcie, film lub odpowiedź wysłane bez zasięgu nie giną — docierają same po odzyskaniu połączenia, a gość widzi stan wysyłki.
- Aplikacja działa w aktualnych przeglądarkach na iPhone'ach i telefonach z Androidem, bez instalowania aplikacji ze sklepu.
- Zdjęcia, filmy, nazwiska gości (poza wyszukiwarką miejsc w jej oknie czasowym) i wyniki nie są dostępne dla nikogo bez kodu.
- Para młoda (z konta admina) pobiera zdjęcia i filmy w oryginalnej jakości, w jakiej zostały wysłane lub wgrane.
- Galeria jest dostępna dla gości z kodem bezterminowo, dopóki admin jej nie wyłączy.
- Gość może poprosić o usunięcie swojego zdjęcia lub filmu i zostaje ono usunięte.

## Business Logic

Aplikacja odblokowuje każdemu kontu gościa kolejne zadanie główne dopiero po wykonaniu poprzedniego i nie wcześniej niż o ustalonej godzinie, udostępnia zadania poboczne tylko w ich oknach czasowych, automatycznie sprawdza wykonanie zadania i przyznaje za nie punkty raz na konto.

Wejścia: lista zadań przygotowana przez admina (typ, treść, punkty, kolejność, godzina odblokowania lub okno czasowe, czy można pominąć, czy liczy się do punktacji), godziny startu i końca gry, odpowiedzi gości (zdjęcie, film, tekst, wybrana opcja, zeskanowany lub wpisany kod, obecność w miejscu). Wyjście: aktualne zadania widoczne dla konta gościa oraz jego punkty; ranking widoczny dla admina, a po publikacji podium dla gości.

Doprecyzowania:
- Jeśli automatyczna weryfikacja odrzuci zdjęcie, gość widzi to i może spróbować ponownie; po 3 odrzuconych próbach zadanie zalicza się samo, żeby gość nie utknął.
- Zadanie otwarte na jednym urządzeniu konta jest zablokowane na pozostałych; blokada wygasa po 5 minutach bez aktywności.
- Okna zadań pobocznych admin ustawia ręcznie tak, by omijały punkty programu wesela — aplikacja nie zna programu wesela.
- Zadania oznaczone jako „poza punktacją” (wyjątkowe zadania poboczne, FR-013) nie dodają punktów.
- Równa liczba punktów = to samo miejsce w rankingu.

## Access Control

### Role

- **Gość** — jedno konto na parę gości albo na osobę, która przychodzi sama; para gości wykonuje zadania wspólnie i ma jeden wynik. Para młoda nie ma konta gościa i nie gra. Logowanie przez zeskanowanie lub wpisanie kodu przypisanego do konta. Z jednego konta można korzystać na kilku urządzeniach jednocześnie.
- **Administrator** — logowanie loginem i hasłem, z możliwością odzyskania dostępu. Administratorów może być kilku; jedno z kont admina należy do pary młodej (przygotowanie zadań przed weselem, odbiór materiałów po uroczystości).

### Dostęp bez logowania

- Strona główna i instrukcja gry — publiczne.
- Plan stołów — publiczna wyszukiwarka po imieniu i nazwisku (bez pełnej listy gości), działająca tylko w oknie czasowym ustawionym przez admina (w praktyce wesele i poprawiny).

### Dostęp z kodem

- Panel gościa z zadaniami — tylko z kodem gościa.
- Galeria po weselu — tylko dla gości z kodem, a nie dla dowolnej osoby z internetu, i dopiero po ręcznej publikacji przez admina (po przejrzeniu i wybraniu materiałów). Przed publikacją materiały widzi tylko admin. Admin może wygenerować jeden uniwersalny kod do galerii dla wszystkich (bo goście po weselu mogą zgubić swoje kody); kod uniwersalny daje dostęp tylko do galerii.
- Wyniki gry (podium) — tylko dla gości z kodem, po ręcznej publikacji przez admina. W trakcie gry ranking widzi tylko admin.

## Non-Goals

- **Brak obsługi wielu wesel w jednej aplikacji** — MVP obsługuje tylko jedno wesele; wersja dla innych par może przyjść kiedyś, ale nie teraz.
- **Brak aplikacji natywnej ze sklepu (App Store / Google Play)** — wszystko działa w przeglądarce telefonu.
- **Brak rankingu na żywo dla gości** — w trakcie gry ranking widzi tylko admin; wyniki (podium) pokazuje on ręcznie po zakończeniu (FR-017, FR-022).
- **Brak ręcznego zatwierdzania zdjęć do punktacji przez admina** — ani w trakcie, ani po imprezie; zaliczenie zadania i punkty wynikają z automatycznej weryfikacji (FR-011). Nie dotyczy to przeglądu galerii przed publikacją (FR-020), który admin robi ręcznie i który nie wpływa na punkty.

## Open Questions

Brak — wszystkie otwarte pytania rozstrzygnięte w sesji 2026-12-15.

---

Poniższe sekcje nie są częścią schematu PRD.

## MVP flow

1. Gość wpisuje imię i nazwisko → widzi swój stół i miejsce na planie sali.
2. Gość skanuje albo wpisuje swój kod → wchodzi do swojego panelu.
3. Czyta krótką instrukcję: czym jest gra i jak liczone są punkty.
4. Gra startuje automatycznie o ustalonej godzinie → gość widzi pierwsze zadanie główne.
5. Robi zdjęcie (np. z kimś) i je wysyła.
6. Dostaje punkty → odblokowuje się następne zadanie główne.

Wcześniej admin przygotował listę zadań. Dodatkowo admin może dodać zadanie poboczne na żywo w trakcie imprezy.

Zakres: użytkownik wybrał pełny zakres od razu (wszystkie typy zadań, zadania poboczne, wyjątki, panel admina, galeria, wyniki), a nie rdzeń z kolejnymi warstwami.

## Timeline budget

- Twardy termin: 2027-09-18 (data wesela).
- Szacunek: ~36 tygodni pracy po godzinach, z ~3 tygodniami zapasu na testowe rozgrywki przed weselem.

## Timeline acknowledgment

Acknowledged on 2026-12-15: 36-week MVP requires sustained dedication; user accepted.

## Forward: tech-stack

Informational for the tech-stack selection step — NOT part of the PRD.

- From seed: SPA in Angular using its newest features (signals, resources, lazy-loading, `@defer`, standalone components), DDD architecture.
- From FR-011 discussion: user's idea for automatic photo verification is AI-based.
