---
project: kamilajordan
researched_at: 2026-12-17
recommended_platform: Supabase (Pro, eu-central-1 Frankfurt) + Cloudflare Workers Static Assets (frontend)
runner_up: Cloudflare Workers (pełny stos: Workers + Durable Objects + R2 + D1)
context_type: mvp
tech_stack:
  language: TypeScript
  framework: Angular 22.2 (SPA, bez SSR, @angular/build:application)
  runtime: przeglądarka (statyczny build) + Supabase (Postgres, Edge Functions na Deno)
---

## Recommendation

**Backend na Supabase (plan Pro w czasie testów i wesela, region Frankfurt), frontend Angulara jako statyczne pliki na Cloudflare Workers Static Assets.**

Projekt wymaga wielu funkcji backendu: logowania admina z odzyskiwaniem hasła, realtime (widok admina na żywo, blokada zadania między urządzeniami), dokładnych zaplanowanych zdarzeń zmienianych w trakcie wesela, wznawianego uploadu dużych filmów i kontroli dostępu „tylko z kodem”. Supabase daje to wszystko gotowe, a programista pracuje sam, po godzinach, i stawia DX ponad koszt (wywiad). Każda z sześciu ocenianych platform hostingowych dałaby tylko klocki, z których te funkcje trzeba napisać samemu. Kontekst: jeden region (Polska), zewnętrzni dostawcy są dozwoleni, nie trzeba trzymać stałego procesu po swojej stronie, a powiadomienia push są wymagane.

Statyczny frontend kosztuje na Cloudflare 0 zł. Platforma ma 5/5 w kryteriach agent-friendly i będzie gotowym celem archiwizacji galerii do R2 po weselu.

## Platform Comparison

Ocena: Pass = 1, Partial = ½, Fail = 0. Badanie z 2026-12-17.

| Platforma | CLI-first | Managed/Serverless | Docs dla agentów | Stabilny deploy | MCP | Suma |
|---|---|---|---|---|---|---|
| Cloudflare Workers + Static Assets | Pass | Pass | Pass | Pass | Pass | 5 |
| Supabase (jako backend, w parze ze statycznym hostingiem) | Pass | Pass | Pass | Partial | Pass | 4,5 |
| Railway | Partial | Pass | Pass | Pass | Pass | 4,5 |
| Vercel | Partial | Pass | Pass | Pass | Pass | 4,5 |
| Netlify | Partial | Pass | Pass | Partial | Pass | 4 |
| Render | Partial | Pass | Pass | Pass | Partial | 4 |
| Fly.io | Partial | Partial | Pass | Pass | Partial | 3,5 |
| OVHcloud (VPS Warszawa + Object Storage) | Pass | Fail | Pass | Fail | Pass | 3 |

- **Cloudflare Workers.**
  - Narzędzia: `wrangler deploy`, `wrangler rollback`, `wrangler tail` oraz llms.txt dla każdego produktu. Serwery MCP: API i dokumentacja.
  - R2: 10 GB za darmo, potem 0,015 $/GB-mies.; od 2027-01-01 cena rośnie do 0,0185 $. Transfer wychodzący jest bezpłatny.
  - Realtime i timery są dostępne tylko przez Durable Objects (własny model Cloudflare).
  - Limity: 128 MB pamięci, 100 MB na treść żądania (Free/Pro).
  - Zmiany Cron Triggers rozchodzą się do 15 minut.
  - Workers AI: jedyny model oznaczony jako vision to Llama 3.2 Vision. Licencja tego modelu może wykluczać użytkowników z UE (do weryfikacji).
  - Pages nie jest wycofane, ale Durable Objects działają tylko w Workers.
- **Supabase.**
  - CLI v3 (3.6.0): `start` (lokalny stos w Dockerze), `db push/diff`, `migration`, `functions deploy`, `logs --output-format json`. Do tego llms.txt i oficjalny MCP z `read_only=true`.
  - Region Frankfurt `eu-central-1`.
  - Gotowe usługi: Auth (anonimowe logowanie, e-mail/hasło z odzyskiwaniem), Realtime (Broadcast, Presence, Postgres Changes), Storage z uploadem wznawianym (TUS, porcje po 6 MB), RLS, Cron (pg_cron: od 1 s, zmienialny przez SQL w locie) oraz Edge Functions (256 MB, 2 s CPU, 400 s czasu ściennego na Pro).
  - Partial w deployu: migracje bazy idą tylko do przodu, a branching jest w becie.
  - Plan Free odpada na produkcję: projekt usypia po 7 dniach bez aktywności, limit to 50 MB na plik i 1 GB miejsca.
- **Railway.**
  - Stale działający proces Node to najprostszy model dla realtime i schedulera w procesie.
  - Buckets: GA od 2025-11-28, transfer bezpłatny. Region Amsterdam; nie potwierdzono, że buckets są w nim dostępne.
  - Brak rollbacku z CLI (tylko w dashboardzie). Cron najczęściej co 5 min.
  - Railway Websites (hosting statyczny) wystartowało 2026-12 i jest bardzo nowe.
- **Vercel.**
  - W praktyce wymaga planu Pro (20 $/mies.): Blob na Hobby ma limit 1 GB, a cron na Hobby działa raz dziennie.
  - Schedules są w **becie**. WebSockety mają GA od niedawna (2026-10, potwierdzone tylko w źródle wtórnym).
  - `vercel logs --follow` jest przestarzałe i nie ma podglądu logów na żywo.
  - Blob: transfer kosztuje 0,05 $/GB, a pliki powyżej 512 MB nie są cache'owane.
- **Netlify.**
  - Realtime (Netlify Server) jest w **Early Access**; GA planowane na 2027-01-07.
  - Region fra tylko na Pro. Limit treści żądania funkcji to 6 MB, a Blobs nie mają uploadu prosto z przeglądarki.
  - Rollback tylko przez UI lub API.
- **Render.**
  - Nie ma storage na pliki (jest dopiero na tablicy pomysłów).
  - Transfer: 5 GB w planie Hobby, potem 0,15 $/GB.
  - Rollback tylko przez dashboard lub API. Blueprints w MCP są w public alpha.
- **Fly.io.**
  - Region `waw` usunięto. 2026-12-10 ogłoszono konsolidację do 6 regionów (migracje do marca 2027).
  - Scheduled Machines nie gwarantują dokładnej godziny.
  - MCP w becie, bez możliwości deployu.
  - Rollback to ponowny deploy starego obrazu.
- **OVHcloud.**
  - Web PaaS zamknięto 2025-01-31. Hosting współdzielony nie obsługuje realtime.
  - Jedyna sensowna opcja to goły VPS (Warszawa, ~38 zł/mies. za 4 vCPU i 8 GB), na którym system, TLS, backupy i deploy są po stronie programisty.
  - Mocne strony: `ovhcloud-cli`, Terraform, llms.txt, MCP (GA według Labs, na niektórych stronach jeszcze Beta).
  - Przydatne jako pojedyncze części: Object Storage (bez opłat za transfer) i **AI Endpoints** z modelami vision Qwen2.5-VL i Qwen3-VL (UE, ~0,9 za 1 mln tokenów; waluty nie podano). To kandydat do weryfikacji zdjęć.

### Shortlisted Platforms

#### 1. Supabase + Cloudflare Workers Static Assets (Recommended)

Supabase daje gotowe prawie wszystkie wymagania PRD, które na innych platformach trzeba pisać samemu:
- logowanie admina z odzyskiwaniem hasła (FR-005),
- realtime dla widoku admina i blokady zadania (FR-004, FR-017),
- dokładne zdarzenia czasowe, które admin przesuwa w trakcie wesela (FR-008, FR-015),
- wznawiany upload filmów przy słabym zasięgu (NFR),
- RLS dla „tylko z kodem” (Access Control).

Pod spodem jest standardowy Postgres, więc uzależnienie od dostawcy jest mniejsze niż przy Durable Objects. Frontend jako czysty statyczny build na Cloudflare kosztuje 0 zł i ma rollback z CLI w kilka sekund.

#### 2. Cloudflare Workers (pełny stos)

Ma najwyższy wynik w kryteriach (5/5) i najniższy koszt (~5–10 $/mies.). Przegrywa, bo większość funkcji trzeba napisać samemu: realtime i blokady na Durable Objects, logowanie, wznawiany multipart upload do R2, przeliczanie harmonogramu. Do tego dochodzą twarde limity Workera (128 MB pamięci, brak pełnego Node) i niepewna licencja modelu vision w UE.

#### 3. Railway

Stały proces Node to najprostszy model mentalny: Express/Fastify, WebSockety i scheduler w procesie. Do tego Postgres i bucket S3 bez opłat za transfer, koszt ~10–20 $/mies. Przegrywa z Supabase z dwóch powodów: realtime, logowanie z odzyskiwaniem i wznawiany upload nadal trzeba napisać samemu, a rollback wymaga dashboardu.

## Anti-Bias Cross-Check: Supabase + Cloudflare Workers Static Assets

(Pierwotna rekomendacja, Cloudflare Workers jako pełny stos, przeszła ten sam test. Właściciel uznał jej wady za zbyt duże, co doprowadziło do zmiany. Wyniki tamtego testu są uwzględnione w opisie wariantu nr 2.)

### Devil's Advocate — Weaknesses

1. **Logowanie kodem gościa trzeba zbudować samemu.** Supabase nie ma logowania „kodem”. Każde urządzenie robi `signInAnonymously()`, a funkcja (RPC albo Edge Function) wiąże anonimowego użytkownika z kontem gościa. Para z dwoma telefonami to dwóch użytkowników auth przypiętych do jednego `guest_id`. Błąd w tym mapowaniu albo w politykach RLS oznacza wyciek zdjęć albo podwójne punkty (guardrail z PRD).
2. **Limit 30 anonimowych logowań na godzinę z jednego IP.** Goście korzystają z własnych danych mobilnych, a nie ze wspólnego Wi-Fi, więc ryzyko jest małe. Polscy operatorzy stosują jednak CGNAT: wiele telefonów w tej samej sieci i komórce może wychodzić przez wspólny publiczny adres IP. Limit warto podnieść w ustawieniach Auth przed weselem.
3. **Edge Functions nie przetworzą mediów.** Mają 2 s CPU i 256 MB pamięci. Konwersja HEIC, miniatury i ZIP z ~200 GB oryginałów (FR-020) nie są możliwe po stronie serwera. Zostają transformacje obrazów Supabase (5 $ za 1000 obrazów źródłowych ponad 100), obróbka w przeglądarce albo pobieranie przez S3 (np. rclone).
4. **Spend cap i transfer.** Spend cap jest domyślnie włączony. Przekroczenie limitów (250 GB transferu, 100 GB miejsca), gdy zbiegną się wesele i pliki fotografa, może ograniczyć usługę w najgorszym momencie. Wyłączenie capa oznacza 0,09 $/GB za transfer bez cache.
5. **Dwóch dostawców plus trzeci od AI.** Dwa dashboardy, dwa zestawy sekretów, konfiguracja CORS i adresów przekierowań Auth. Każdy z nich może mieć awarię w dniu wesela.

### Pre-Mortem — How This Could Fail

Zespół uznał, że Supabase „ma wszystko”, i nie przetestował logowania gości pod obciążeniem. Na weselu 60 telefonów zalogowało się w ciągu 10 minut przez dane mobilne. Część gości jednego operatora wychodziła przez wspólny adres CGNAT, więc limit anonimowych logowań zablokował kilka osób, a admin nie wiedział, gdzie go zmienić. Zasięg komórkowy w sali był słaby, a Wi-Fi nie było jako zapasu. Mapowanie urządzeń na konto gościa miało lukę w RLS: drugi telefon pary widział zadania, ale nie mógł wysłać zdjęcia. Dopisywanie migracji w trakcie wesela skończyło się `db push` bez testu, a cofnąć się nie dało. Odblokowania zadań oparto na osobnych zadaniach pg_cron dla każdej godziny. Gdy program wesela się przesunął, admin musiał je ręcznie przepisywać. Powiadomienia push nie dotarły do iPhone'ów, bo nikt nie dodał strony do ekranu głównego. Filmy wysyłano zwykłym uploadem zamiast TUS. Gdy iOS uśpił kartę przeglądarki, upload zaczynał się od zera. Po weselu fotograf wgrał 150 GB i spend cap zablokował wgrywanie w środku pracy. Rok później Supabase Pro nadal naliczał 30 $ miesięcznie, bo nikt nie przeniósł archiwum.

### Unknown Unknowns

- **Supabase CLI to już wersja 3 (3.6.0).** Zmiany na projekcie hostowanym wymagają `--yes` albo zmiennej `SUPABASE_YES` w powłoce; nie czyta jej z pliku `.env`. Wiele poradników i odpowiedzi agentów pokazuje składnię v1 i v2.
- **Domena z OVH na Cloudflare wymaga przeniesienia DNS.** Własna domena dla Workera działa tylko, gdy strefa DNS jest na Cloudflare, czyli nameservery trzeba zmienić z OVH na Cloudflare. Rejestracja zostaje w OVH. Wariant tylko z CNAME wymaga planu Business. Rekordy poczty i inne trzeba przenieść ręcznie.
- **Push na iOS działa tylko z PWA dodanej do ekranu głównego** (iOS 16.4+). To nie zależy od platformy, ale wpływa na instrukcję gry (FR-007) i proces wejścia gościa.
- **Wznawianie uploadu działa tylko przy otwartej stronie.** iOS Safari nie obsługuje Background Sync. TUS wznawia po odświeżeniu (fingerprint w localStorage), ale nie wyśle pliku w tle. Interfejs musi to komunikować.
- **Darmowy projekt Supabase usypia po 7 dniach bez aktywności.** Nadaje się na staging, nie na produkcję. Projekt Pro trzeba założyć przed próbą generalną (FR-018).
- **`@cloudflare/vitest-pool-workers` wymaga Vitest ^4, a projekt ma Vitest 5.** Nie przeszkadza to przy czysto statycznym frontendzie, ale przy późniejszym Workerze (np. archiwum galerii) testy wymagałyby osobnej konfiguracji.

## Operational Story

- **Preview deploys:** `npx wrangler versions upload` daje adres podglądu dla każdej wersji frontendu bez przełączania produkcji. W GitHub Actions uruchamiany jest na PR. Frontend z podglądu łączy się z osobnym projektem Supabase **staging** (plan Free). Branching Supabase jest w becie i nie jest używany. Zmiany bazy testuje się lokalnie przez `npx supabase start` i `npx supabase db reset`.
- **Secrets:**
  - We frontendzie (`environment.ts`) jest tylko adres projektu i klucz publiczny (anon/publishable). Jest jawny z założenia, a ochronę daje RLS.
  - Klucz `service_role`, klucz API do AI i prywatny klucz VAPID trafiają do `npx supabase secrets set …`. Czytają je tylko Edge Functions i właściciel.
  - W GitHub Secrets są tokeny CI: `CLOUDFLARE_API_TOKEN`, `SUPABASE_ACCESS_TOKEN`, `SUPABASE_DB_PASSWORD`.
  - Rotacja: nowy klucz w dashboardzie, potem `secrets set` i redeploy funkcji.
- **Rollback:**
  - Frontend: `npx wrangler rollback [VERSION_ID]`, zajmuje kilka sekund.
  - Edge Functions: `npx supabase functions deploy <name>` z poprzedniego commita, zajmuje minuty.
  - Baza: **nie ma automatycznego cofania**. Naprawia się ją kolejną migracją. W ostateczności zostaje przywrócenie dziennego backupu Pro z dashboardu, co oznacza utratę danych od ostatniego backupu.
  - Zasada: żadnych migracji w dniu wesela.
- **Approval:**
  - Wymaga człowieka:
    - `supabase db push` na produkcję, każde `db reset` na zdalnej bazie (zakaz) i usuwanie danych ze Storage;
    - zmiany planu, spend cap i limitów Auth;
    - rotacja kluczy, zmiany DNS i reset gry.
  - Agent może sam: deploy podglądów frontendu, deploy frontendu na produkcję po merge (CI), czytanie logów, zapytania tylko do odczytu przez MCP Supabase (`read_only=true`, `project_ref` ograniczony do jednego projektu) i lokalny stos.
- **Logs:**
  - `npx supabase logs --output-format json`: logi Auth, Postgres, Edge Functions, Storage i Realtime.
  - Supabase MCP w trybie tylko do odczytu.
  - Frontend statyczny nie generuje logów serwera, więc błędy klienta trzeba zbierać osobno (np. tabela `client_errors` albo narzędzie do raportowania błędów).
  - `npx wrangler tail` przyda się dopiero przy Workerze z kodem (archiwum galerii).

## Cost Estimate

Cenniki z 2026-12-17, kwoty netto. Przyjęty kurs ~4 zł za 1 $.

| Etap | Okres | Miesięcznie | Razem |
|---|---|---|---|
| Budowa: Supabase Free (staging) + lokalny stos, Cloudflare Free | sty–cze 2027 | ~0 $ | ~0 zł |
| Testy i wesele: Supabase Pro (25 $, w tym 10 $ na compute), AI do weryfikacji zdjęć (~2 000 zdjęć × do 3 prób, kilka $ jednorazowo) | lip–wrz 2027 | ~25–30 $ | ~80–95 $ ≈ 320–380 zł |
| Galeria na Supabase: Pro + ~100 GB ponad limit (~0,0213 $/GB) + transfer ponad 250 GB (0,09 $/GB) | paź–gru 2027 | ~27–32 $ | ~85–95 $ |
| Archiwum: R2 (~200 GB × 0,0185 $, transfer 0 $) + Worker na planie Free | od sty 2028 | ~4 $ ≈ 15–20 zł | — |

Około roku po weselu (z archiwizacją): **~215 $ ≈ 860 zł**. Bez archiwizacji: ~440 $ ≈ 1 750 zł.

## Risk Register

| Risk | Source | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| Limit 30 anonimowych logowań na godzinę z jednego IP blokuje gości za wspólnym adresem CGNAT operatora komórkowego (goście używają danych mobilnych, nie Wi-Fi sali) | Devil's advocate | L | H | Przed próbą generalną podnieść limit w Auth → Rate Limits. Test: 60 logowań w 5 min z jednego IP. |
| Słaby zasięg komórkowy w sali; brak Wi-Fi jako zapasu | Research finding (PRD) | M | H | Przed weselem sprawdzić zasięg głównych operatorów w sali. Aplikacja lekka (mały bundle, miniatury), kolejka uploadów TUS, plan stołów w buildzie. Rozważyć Wi-Fi sali jako zapas. |
| Luka w mapowaniu urządzeń na konto gościa i w RLS: wyciek zdjęć albo podwójne punkty | Devil's advocate | M | H | Tabela `guest_devices(auth_user_id, guest_id)` i unikalne `(guest_id, task_id)` dla zaliczeń. Testy polityk RLS (pgTAP albo testy SQL w `supabase test db`). `supabase db advisors` w CI. |
| Migracja w dniu wesela psuje bazę i nie da się jej cofnąć | Pre-mortem | M | H | Zamrożenie schematu tydzień przed weselem. Zmiany tylko forward-fix, najpierw na stagingu. Sprawdzić, kiedy jest dzienny backup Pro. |
| Spend cap ogranicza usługę podczas wesela albo wgrywania plików fotografa | Devil's advocate | M | H | Tydzień przed weselem świadomie wyłączyć spend cap i ustawić alert kosztów. Materiały fotografa wgrać po weselu albo do archiwum R2. |
| Odblokowania zadań nie nadążają za zmianami godzin | Pre-mortem | M | M | Jedno zadanie pg_cron co minutę czyta tabelę harmonogramu. Admin zmienia tabelę, nie cron. Dokładniejsze godziny dają widoki SQL liczone na `now()` przy odczycie. |
| Push nie dociera do iPhone'ów | Unknown unknowns | H | M | Instrukcja „Dodaj do ekranu głównego” w procesie wejścia. Push tylko jako dodatek: zadania pojawiają się także przy otwartej aplikacji przez Realtime. |
| Filmy giną przy słabym internecie albo uśpionej karcie iOS | Pre-mortem / Unknown unknowns | M | H | TUS (np. Uppy z tus-js-client) z fingerprintem w localStorage i kolejka w IndexedDB. Interfejs pokazuje „nie zamykaj strony”. Limit długości filmu dla każdego zadania (FR-012). |
| Edge Functions nie przetworzą HEIC ani dużych plików i nie zrobią ZIP-a | Devil's advocate | H | M | Weryfikacja AI na miniaturze robionej w przeglądarce. Galeria przez transformacje obrazów Supabase. Pobranie całości przez S3 i rclone (instrukcja dla pary). |
| Licencja modelu vision Workers AI wyklucza UE (niepotwierdzone) | Research finding | M | M | Nie używać Workers AI. Weryfikacja przez zewnętrzne API: OVH AI Endpoints (Qwen2.5-VL, UE) albo Claude/Gemini. Decyzja w planie funkcji. |
| Przeniesienie DNS z OVH na Cloudflare psuje pocztę lub inne rekordy | Unknown unknowns | M | M | Przed zmianą nameserverów wyeksportować strefę z OVH i porównać rekordy MX/TXT po imporcie do Cloudflare. Zmianę zrobić długo przed weselem. |
| Koszt galerii „bezterminowo” na Supabase Pro (~30 $/mies.) | Research finding | H | L | Archiwizacja ~3 mies. po weselu: `rclone` z S3 Supabase do R2, mały Worker z kodem galerii, potem wyłączenie projektu Supabase. |
| Składnia CLI v3 Supabase różni się od poradników | Unknown unknowns | M | L | Zapisać w AGENTS.md: CLI v3, `SUPABASE_YES` w CI, sprawdzać `--help` zamiast poradników. |
| Awaria Supabase lub Cloudflare w dniu wesela | Devil's advocate | L | H | Plan stołów (FR-001) także jako statyczny JSON w buildzie frontendu, który działa bez backendu. Wydruk kodów i planu sali jako plan awaryjny. |

## Getting Started

Sprawdzone 2026-12-17 dla wersji w repo: Angular 22.2 (`@angular/build:application`, build trafia do `dist/kamilajordan/browser`), wrangler 4.175, Supabase CLI 3.6.0 i `@supabase/supabase-js` 2.120.1 (wersja bez blokad nawigatora, czyli bez znanego problemu `NavigatorLockAcquireTimeoutError` w Angularze).

1. **Lokalny backend:** zainstalować Docker Desktop (~7 GB RAM dla stosu), potem `npx supabase init` i `npx supabase start`. Adres i klucz anon wpisać do `src/environments/environment.development.ts`. Potem `npm i @supabase/supabase-js`.
2. **Projekty Supabase:**
   - staging (Free) i, od lipca 2027, produkcja (Pro), oba w regionie Frankfurt;
   - `npx supabase login`, `npx supabase link --project-ref <ref>`, `npx supabase db push`;
   - w CI eksportować `SUPABASE_YES=1`.
3. **Frontend na Cloudflare:** utworzyć `wrangler.jsonc` (statyczne pliki, bez kodu Workera):
   ```jsonc
   {
     "name": "kamilajordan",
     "compatibility_date": "2026-12-17",
     "assets": {
       "directory": "./dist/kamilajordan/browser",
       "not_found_handling": "single-page-application"
     }
   }
   ```
   Następnie `npm run build` i `npx wrangler deploy`.
4. **Domena:** dodać strefę `kamilajordan.pl` w Cloudflare (Free), zaimportować rekordy z OVH, zmienić nameservery w panelu OVH i dodać Custom Domain do Workera. Adresy przekierowań Auth w Supabase ustawić na `https://kamilajordan.pl`.
5. **MCP dla agenta:** dodać Supabase MCP w trybie `read_only=true` z `project_ref` stagingu oraz MCP dokumentacji Cloudflare (`https://docs.mcp.cloudflare.com/mcp`).

## Out of Scope

The following were not evaluated in this research:
- Docker image configuration
- CI/CD pipeline setup
- Production-scale architecture (multi-region, HA, DR)
- Szczegółowy wybór dostawcy AI do weryfikacji zdjęć (kandydaci: OVH AI Endpoints Qwen2.5-VL, Claude, Gemini) — decyzja w planie funkcji
