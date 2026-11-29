## Salut! 👋
Aici sunt scraperele pentru proiectul peviitor.ro

##

## Cum lucram: de la firma la scraper validat
Totul e legat intr-un singur flux, pe pagina de evidenta: https://peviitor-scrapers.github.io/peviitor-evidenta/
(cod si date: https://github.com/peviitor-scrapers/peviitor-evidenta ; tutorial: https://github.com/peviitor-scrapers/peviitor-evidenta/blob/main/TUTORIAL.md)

1. **Alegi** o firma: pagina -> Konig -> "de scrapat" -> bifezi "doar libere".
2. **Rezervi** firma: butonul "Rezerva" deschide un formular completat cu CIF-ul; apesi "Submit new issue" si un Action adauga rezervarea in `config/alocari.csv` (numele tau vine din contul de GitHub; doar membrii organizatiei). Rezervarea tine 14 zile; daca pana atunci nu apare repo-ul, firma redevine libera.
3. **Construiesti** scraperul din template-ul Brewtality-3-16 (https://github.com/peviitor-scrapers/Brewtality-3-16) cu `node setup.js` sau `python setup.py`, intr-un repo nou in aceasta organizatie. `id` din `company.json` trebuie sa fie CIF-ul rezervat: asa leaga pagina repo-ul de firma si marcheaza rezervarea "in_lucru".
4. **Publici**: workflow-ul repo-ului ruleaza zilnic si duce joburile in Solr; CI-ul trebuie sa fie verde.
5. **Validezi**: scraperul apare in pagina la "Top utilizatori" -> "Scrapere". Validat = firma activa in Solr, joburi in Solr, cel putin 90% din joburi respecta standardul, CI verde, scor >= 80.
6. **Predai** sau intretii: acelasi formular ("Preda / renunta" din pagina): predai firma altcuiva sau renunti la ea.

Legatura dintre toate este CIF-ul. Coloana "responsabil" din pagina arata cine se ocupa de fiecare scraper (implicit autorul principal al repo-ului; o rezervare activa il inlocuieste).
Pagina mai arata pontajul voluntarilor (zilele cu commit-uri, nu orele lucrate).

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
      
