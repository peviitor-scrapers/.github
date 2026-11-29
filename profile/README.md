## Salut! 👋
Aici sunt scraperele pentru proiectul peviitor.ro

##

## Evidenta, clasament si pontaj
Pagina cu evidenta firmelor (Konig si Solr), topul scraperelor validate si pontajul voluntarilor:
https://peviitor-scrapers.github.io/peviitor-evidenta/ (cod si date: https://github.com/peviitor-scrapers/peviitor-evidenta)

* **Cine se ocupa de un scraper**: coloana "responsabil" din pagina. Ca sa rezervati o firma, apasati "Rezerva" in tabelul "De scrapat" (sau adaugati o linie `cif,responsabil,status,data,nota` in `config/alocari.csv`). Rezervarea tine 14 zile; daca pana atunci nu apare repo-ul, firma redevine libera, iar filtrul "doar libere" o arata din nou. Daca exista deja repo, firma apare "in_lucru". Predare: schimbati responsabilul in acelasi rand.
  Tutorial de folosire: https://github.com/peviitor-scrapers/peviitor-evidenta/blob/main/TUTORIAL.md
* **Scraper validat** = firma activa in Solr, joburi in Solr, calitate buna a joburilor, CI verde. Detalii in README-ul repo-ului peviitor-evidenta.

## Componentele unui repo de tip scraper
Un repo de tip scraper este un proiect care contine mai multe sectiuni: parte de cod, parte de testare, parte de automatizare, parte de prezentare / documentare.

Proiectul este structurat astfel:
* in root avem:
    - fisierele pentru proiectele OpenSource: README.md, LICENSE, CODE_OF_CONDUCT.md, CONTRIBUTING.md,  SECURITY.md
    - versionare: CHANGELOG.md

* folderul scraper:
    - aici este codul care face scraping si duce locurile de munca in peviitor.ro prin api

* folderul tests:
    - aici sunt testele automate care verifica scraperul si consistenta repo-ului
 
* folderul docs:
    - scraperul are o interfata Web; aici gasim partea de HTML care prezinta scraperul prin GitHUB Pages
    - aici gasim joburile in format MD in fisierul jobs.md
    - aici gasim Rezultatele testelor automate in folderul test-results/
* folderul ai:
    - aici gasim prompturile care creaza/mentine/verifica scraperul
    - prompturile se pot rula in opencode sau claude code sau antigravity sau orice alt agentic AI tool
      
 * GitHUB Actions:
     - aici sunt workflow-urile care fac sa functioneze scraperul zilnic
     - Oportunitati SI Cariere (job-seeker-ro-spider.yml) este scraperul
     - Automation Tests (automation-testing.yml) este workflow-ul pentru teste automate dar si cel care se asigura ca in company exista compania
     - Deep Validate Jobs (job-deep-validate.yml) este workflowul care valideaza si textul din "job description page" pentru a determina daca job-ul este expirat
     - Template Sync Check (automation-template-sync-check.yml) este workflowul care verifica daca a aparut o noua versiune fata de template-ul din care a fost creat acest scraper
     - Recovery from DISASTER (job-recovery-from-disaster.yml) reface datele despre companie in company core in caz ca s-a pierdut compania din SOLR
     - pages-build-deployment - responsabil cu creare si deploy in GitHUB Pages din folderul docs

  * sectiunea About a repo-ului contine:
      - descrierea proiectului
      - link spre pagina de prezentare a scraperului
      - cele doua topicuri: job-seeker-ro-spider; peviitor-ro
      
