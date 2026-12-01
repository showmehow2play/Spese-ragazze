# Spese Rebecca & Clarissa

Web app statica (HTML + JavaScript) con database e login su Supabase.

## File da caricare su GitHub (tutti visibili)
- `index.html`
- `config.js`
- `README.md`
- `workflow_pages.yml` (vedi passo 3: serve come modello da incollare)

## Pubblicazione su GitHub Pages (la chiave NON va nel repository)
1. Crea un repository su GitHub e carica i file qui sopra: *Add file* -> *Upload files*, trascina i file, *Commit changes*.
2. Repository -> **Settings** -> **Secrets and variables** -> **Actions** -> *New repository secret*:
   - `SUPABASE_URL` = Project URL di Supabase
   - `SUPABASE_ANON_KEY` = anon public key di Supabase
3. Crea il workflow dall'interfaccia web (così non servono file nascosti):
   *Add file* -> *Create new file* -> nel campo nome scrivi `.github/workflows/pages.yml` (digitando le `/` GitHub crea le cartelle) -> incolla il contenuto di `workflow_pages.yml` -> *Commit changes*.
4. Repository -> **Settings** -> **Pages** -> *Build and deployment* -> Source = **GitHub Actions**.
5. Il commit del passo 3 avvia la pubblicazione (oppure *Actions* -> *Pubblica su GitHub Pages* -> *Run workflow*). Il sito sarà su `https://<utente>.github.io/<repository>/`.

Il workflow crea `config.js` con i secrets al momento del deploy: la chiave non compare nei file del repository.

## Uso in locale
Scrivi la anon key in `config.js` (`anonKey`) **senza committare** quella modifica.

## Note
- La anon key di Supabase è pensata per essere pubblica nel browser: la protezione sono il login e le regole RLS (script dalla pagina `Genera_Script_Supabase.html`). Il controllo aziendale Block Secrets blocca comunque i token nei commit, per questo la chiave passa dai secrets.
