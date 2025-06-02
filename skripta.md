U redu, kreirat ću detaljnu skriptu temeljem informacija iz priloženih izvora, strukturirajući je kao slijed predavanja o temama Poslovne inteligencije, Skladišta podataka i Rudarenja podataka.

---

### Skripta Predavanja: Poslovna inteligencija, Skladišta i Rudarenje Podataka

**Predavač:** izv. prof. dr. sc. Goran Oreški
**Institucija:** Fakultet informatike u Puli

---

**(Slide 1: Naslov)**
*   **Naslov:** Uvod u poslovnu inteligenciju
*   **Potpis:** izv. prof. dr. sc. Goran Oreški, Fakultet informatike u Puli

**(Slide 2: Sadržaj - Uvod)**
*   Pozdrav svima na uvodnom predavanju o poslovnoj inteligenciji. Danas krećemo s osnovnim pojmovima i razlikama među sustavima.
*   Pokrit ćemo: Transakcijske sustave, Sustave podrške odlučivanju, Korisnike, Primjere sučelja, Pojmove, Tehnologije, metode i alate, Zaključak i Projekt.

**(Slide 3: Transakcijski sustav - Definicija)**
*   Krenimo s transakcijskim sustavima. Oni su temelj svakodnevnog poslovanja.
*   **Transakcijski sustav** (engl. OPerational System - OPS) podržava svakodnevno poslovanje tvrtke.
*   Često ne sadrži dugotrajne povijesne podatke, već se podaci ažuriraju na trenutno stanje.
*   Optimiziran je za brzo procesiranje transakcija.
*   Često se obrađuje jedna transakcija u jednom trenutku (real-time processing).
*   **Ključna prednost** je **brza obrada** s minimalnom latencijom.
*   Osiguravaju **konzistentnost podataka**, **visoku dostupnost** i **integraciju** različitih poslovnih procesa.
*   Koriste se u operativnim procesima gdje je ključna brza i točna obrada transakcija.

**(Slide 4: Transakcijski sustav - Primjeri i Korisnici)**
*   Primjeri transakcijskih sustava uključuju:
    *   Računi na blagajni – izdavanje računa pri kupnji proizvoda.
    *   Bankovne transakcije – uplate, isplate i prijenos sredstava.
    *   Evidencija posjetitelja – registracija dolazaka i odlazaka.
    *   Praćenje pošiljaka – ažuriranje trenutne lokacije paketa.
    *   Bolnički informacijski sustavi – unos i ažuriranje podataka o pacijentima.
    *   Svi projekti iz Baze podataka I i Baze podataka II.
*   Glavni korisnici transakcijskih sustava su **operativni zaposlenici**. To su:
    *   Prodavači i blagajnici – unose i obrađuju kupovine.
    *   Banka i financijski djelatnici – izvršavaju i prate novčane transakcije.
    *   Administrativno osoblje – vodi evidenciju posjetitelja.
    *   Automatizirani sustavi – npr. online narudžbe, bankomati.

**(Slide 5: Sučelje transakcijskog sustava)**
*   Sučelje transakcijskog sustava (UI - User Interface) dizajnirano je za brzu i jednostavnu interakciju.
*   Fokus je na **brzini i točnosti obrade transakcija**.
*   UI ima **minimalan broj elemenata**.
*   Bitna je **velika čitljivost** (brojevi računa, iznosi, statusi).
*   Omogućuje **brzi pristup ključnim funkcijama** (dodavanje, poništavanje, ispis).
*   **Vizualne karakteristike** uključuju neutralne boje, velike fontove, jasne gumbe, minimalistički dizajn i reakciju u stvarnom vremenu.
*   Primjeri sučelja: Blagajnički sustav (POS) s numeričkim unosom, listom proizvoda, brzim tipkama, automatskim ispisom. Bankovni sustav s poljima za unos klijenta, opcijama transakcija, prikazom povijesti, sigurnosnim provjerama. Sustav za evidenciju posjetitelja s brzim skeniranjem i automatskim zapisom.

**(Slide 6: Sustavi podrške odlučivanju - Definicija i Korisnici)**
*   Nasuprot transakcijskim sustavima imamo **sustave podrške odlučivanju**.
*   **DSS sustavi** (engl. Decision Support Systems) podržavaju **strateško donošenje odluka**.
*   Sadrže **povijesne podatke** o poslovanju, koji se ažuriraju periodički.
*   Optimizirani su za **efikasno dohvaćanje velikih skupova podataka**.
*   Dohvaćaju tisuće zapisa u jednom upitu, omogućujući **analizu trendova**.
*   DSS sustavi omogućuju **analizu velikih količina podataka**, za razliku od operativnih sustava.
*   Glavni korisnici DSS sustava su **menadžeri, analitičari i strateški donositelji odluka**. To su:
    *   Menadžeri i direktori – analiziraju pokazatelje i donose strateške odluke.
    *   Financijski analitičari – rade predikcije, analiziraju troškove/prihode.
    *   Marketinški stručnjaci – segmentiraju tržište i optimiziraju strategije.
    *   Istraživači i analitičari – koriste povijesne podatke za modeliranje trendova.

**(Slide 7: Sustavi podrške odlučivanju - Primjeri i Sučelje)**
*   Primjeri sustava podrške odlučivanju:
    *   Analiza poslovanja – praćenje ključnih pokazatelja uspješnosti (KPI).
    *   Segmentacija tržišta – analiza potrošačkih obrazaca.
    *   Financijsko modeliranje – predviđanje prihoda.
    *   Optimizacija lanaca opskrbe – analiza troškova i zaliha.
    *   Izrada strateških izvještaja – usporedba trendova temeljem povijesnih podataka.
*   **Ključne prednosti** DSS sustava: Obrada velikih količina podataka, napredne analitičke mogućnosti (statistika, prediktivni modeli), vizualizacija podataka (grafovi, tablice), integracija s različitim izvorima.
*   Sučelje DSS sustava (UI) dizajnirano je za **brzo i intuitivno donošenje odluka**.
*   Koristi **interaktivne vizualizacije, fleksibilne izvještaje i naprednu analitiku**.
*   UI je vizualni izgled i organizacija podataka koja omogućuje laku analizu.
*   Uključuje **grafičke prikaze**, **prilagodljive dashboarde**, **napredne filter opcije** i više modova prikaza (tablični, grafički, prediktivni).
*   **Vizualne karakteristike**: interaktivni elementi, kombinacija različitih prikaza (tablice, grafikoni, toplinske karte), tamni/svijetli mod, responzivni dizajn.
*   Primjeri sučelja: Poslovni dashboardi za praćenje KPI-ja, Marketinška analitika.

**(Slide 8: Pojmovi: BI vs. DSS vs. BA)**
*   Postoji mnogo pojmova u području analitike podataka.
*   **Poslovna inteligencija (Business Intelligence - BI)** je pojam koji objedinjuje skup metodologija i alata kojima se omogućuje obrada podataka iz različitih izvora s ciljem njihova pretvaranja u informaciju potrebnu za donošenje poslovnih odluka.
*   **Poslovna analitika (Business Analytics - BA)** je proces pretvaranja podataka u uvide kako bi se poboljšalo donošenje poslovnih odluka.
*   U okviru ovog kolegija, pojmove Poslovna inteligencija, Sustavi za potporu odlučivanju (DSS) i Poslovna analitika promatrat ćemo **kao istoznačne koncepte** koji omogućuju analizu podataka i donošenje kvalitetnih poslovnih odluka, iako autori ponekad prave razlike.

**(Slide 9: Klasifikacija poslovnih analitika)**
*   Poslovnu analitiku možemo klasificirati po tipovima:
    *   **Opisna analitika (Descriptive Analytics)**: Odgovara na pitanje: "Što se dogodilo?" Fokusira se na analizu **povijesnih podataka**. Koristi izvještaje, dashboarde i KPI analize. Primjer: Mjesečna analiza prodaje.
    *   **Prediktivna analitika (Predictive Analytics)**: Odgovara na pitanje: "Što će se dogoditi?" Koristi strojno učenje i statističke modele za **predviđanje budućih događaja** temeljem povijesnih podataka. Primjer: Predviđanje potražnje za proizvodima.
    *   **Preskriptivna analitika (Prescriptive Analytics)**: Odgovara na pitanje: "Što trebamo učiniti?" Koristi optimizacijske modele i AI za **preporuku najboljih odluka**. Pomaže u donošenju strateških odluka. Primjer: Određivanje optimalne cijene proizvoda.

**(Slide 10: Skladištenje podataka)**
*   Skladišta podataka su **dio BI**, jer omogućuju analizu i izvještavanje.
*   **Skladišta podataka (Data Warehouse - DW)** su centralizirani sustavi za analizu i izvještavanje.
*   **Data Lake** pohranjuje velike količine **sirovih podataka** u izvornom formatu.
*   Glavna **razlika** je što **DW koristi strukturirane podatke**, dok **Data Lake** omogućuje pohranu **strukturiranih i nestrukturiranih podataka**.

**(Slide 11: Zaključak Uvoda)**
*   Poslovna analitika je **bitna za suvremeno poslovanje**.
*   Omogućuje **donošenje odluka temeljenih na podacima umjesto intuicije**.
*   Pomaže u optimizaciji poslovnih procesa i poboljšanju operativne efikasnosti.
*   Vještine poput dizajna skalabilnih skladišta podataka, rudarenja podataka i napredne analitike pomažu u donošenju strateških odluka temeljenih na podacima.
*   Budućnost BA uključuje **umjetnu inteligenciju i automatizaciju**.

---

**(Slide 12: Naslov)**
*   **Naslov:** Analiza, deskriptivna statistika i vizualizacija podataka
*   **Potpis:** izv. prof. dr. sc. Goran Oreški, Fakultet informatike, Sveučilište Jurja Dobrile, Pula

**(Slide 13: Zašto nas to zanima?)**
*   Analiza podataka je **prvi korak** prije razvoja modela (uključujući modele za skladišta podataka ili rudarenje).
*   Važno je proučiti ulazne podatke i znati ih ispravno vizualizirati.

**(Slide 14: Podaci)**
*   Podaci su **najvažnija komponenta** svakog data science projekta.
*   Različiti aspekti podataka su bitni: **količina, različiti izvori, tipovi, dinamika stvaranja i kvaliteta**. Kvaliteta je ključna!
*   Podaci predstavljaju činjenice prikupljene eksperimentima, opservacijama ili transakcijama.
*   Oni su najniža razina apstrakcije iz koje se izvode informacije i znanje.

**(Slide 15: Analiza podataka - Kvaliteta)**
*   Važne karakteristike koje određuju spremnost podataka za izradu skladišta podataka su:
    *   Pouzdanost izvora
    *   Točnost sadržaja
    *   Dostupnost
    *   Sigurnost i privatnost
    *   Potpunost
    *   Konzistentnost
    *   Vremenska dimenzija
    *   Granularnost
    *   Relevantnost

**(Slide 16: Tipovi podataka)**
*   Na najvišoj razini, podaci se dijele na: **strukturirane, nestrukturirane, polu-strukturirane**.
*   **Strukturirani podaci**: Definirani fiksnom shemom. Nalaze se u relacijskim bazama podataka i proračunskim tablicama. Laki su za obradu.
*   **Nestrukturirani podaci**: Nemaju unaprijed definirani model. Primjeri: tekst (dokumenti, društvene mreže, email), video i audio zapisi. Nisu jednostavni za obradu (iako AI poboljšava ovo).
*   **Polu-strukturirani podaci**: Nemaju relacijsku strukturu, ali imaju neka organizacijska svojstva (npr. oznake) koja olakšavaju analizu (npr. XML, JSON).
*   **Numeričke (kvantitativne)** skale mjerenja: **Intervalne** (jednaki razmaci, bez apsolutne nule) i **Omjerne** (apsolutna nula, sve aritmetičke operacije moguće).
*   Na temelju distribucije: **Diskretni** (određene vrijednosti) i **Kontinuirani** (bilo koja vrijednost u rasponu).

**(Slide 17: Deskriptivna statistika)**
*   Deskriptivna statistika opisuje **osnovne karakteristike prikupljenih podataka**.
*   Ne dopušta izvođenje zaključaka o cijeloj populaciji, samo o uzorku.
*   Često promatra varijable pojedinačno.
*   Ima bitnu ulogu u deskriptivnim modelima – pomaže u razumijevanju i prezentaciji podataka kroz agregacije, tablice i grafove.
*   Metode deskriptivne statistike uključuju **mjere središnje tendencije**, **mjere varijabilnosti**, mjere asimetrije i spljoštenosti.

**(Slide 18: Mjere središnje tendencije)**
*   Ove mjere numerički opisuju **središnju poziciju** unutar skupa podataka.
*   Mjere su:
    *   **Srednja vrijednost**: suma svih podataka podijeljena s brojem podataka.
    *   **Medijan**: središnja vrijednost koja podatke podijeljene po veličini dijeli na dva jednaka dijela.
    *   **Mod**: vrijednost koja se najčešće ponavlja.

**(Slide 19: Vizualizacija podataka)**
*   **Grafikoni** su slikovni prikazi podataka, trendova ili odnosa.
*   Tip grafikona ovisi o vrsti podataka.
*   Osnovna podjela: površinski i linijski.
*   Primjeri korištenih grafikona uključuju linijski grafikon, dijagram rasipanja, stupce, okrugli grafikon, geografski grafikon.

**(Slide 20: Projekt - Checkpoint 1)**
*   Prvi korak u projektu je **Odabir i analiza podataka**.
*   Bitna pitanja za analizu skupa podataka su:
    *   Je li skup podataka **dovoljno velik** (>~50k zapisa)?
    *   Ima li skup **dovoljno različite podatke**?
    *   Ima li skup **vremensku dimenziju**?
    *   Ima li skup **kvantitativne i kvalitativne podatke**?
    *   Ima li skup **puno nedostajućih vrijednosti**?
*   Rezultate analize potrebno je prezentirati.

---

**(Slide 21: Naslov)**
*   **Naslov:** Transakcijski sustavi
*   **Potpis:** izv. prof. dr. sc. Goran Oreški, Fakultet informatike, Sveučilište Jurja Dobrile, Pula

**(Slide 22: Projekt - Poveznica)**
*   U sklopu projekta ćemo .csv skup podataka podijeliti na dva dijela kako bismo simulirali dohvat podataka iz više izvora.
*   Većina podataka bit će pohranjena u relacijskoj bazi podataka – to će biti **naš transakcijski sustav**.
*   Drugi dio (manji dio narudžbi napravljen direktnom prodajom) će biti tekstualna datoteka (.csv) iz okruženja.

**(Slide 23: Transakcijski sustavi - Detaljnije)**
*   Podsjetimo, transakcijski sustavi podržavaju **dnevno poslovanje** (bankarske transakcije, online kupnja, evidencija posjetitelja).
*   Oni su odgovorni za **punjenje baze podataka sustava s podacima** (data capture).
*   Baza podataka (BP) je skup međusobno povezanih podataka.
*   Najčešći načini organizacije transakcijskih podataka su **datotečni sustav** i **relacijska baza podataka (RBP)**.

**(Slide 24: Datotečni sustav vs. RBP)**
*   **Datotečni sustav**: za upravljanje manjim, često nepovezanim količinama podataka. Jednostavne operacije (čitanje, pisanje). **Nedostatci**: redundancija, zavisnost, niska produktivnost. Datoteke su čest izvor za skladišta podataka!
*   **Relacijska baza podataka**: **Neophodna** za današnje transakcijske sustave. Koristi sustav za upravljanje bazama podataka (DBMS). Prije korištenja RBP potrebno ju je **dizajnirati** da efikasno podržava poslovanje.

**(Slide 25: Dizajn baze podataka)**
*   Dizajn baze podataka uključuje tri razine:
    *   **Konceptualni dizajn**: ER model.
    *   **Logički dizajn**: Relacijski model.
    *   **Fizički dizajn**: Implementacija.
*   Rezultat dizajna su **modeli** – apstraktna reprezentacija stvarnosti.
*   Modeliranje je umjetnost **apstrakcije** – znanje što uključiti, a što izostaviti.

**(Slide 26: Konceptualni dizajn - ER model)**
*   **Entity-Relationship (ER) model** koristi se za konceptualni dizajn.
*   Glavne komponente su:
    *   **Entiteti**: objekti ili predmeti od interesa (fizički i apstraktni). Prikazuju se kao pravokutnici. Prepoznaju se kao imenice.
    *   **Atributi**: svojstva entiteta (činjenice, detalji). Prikazuju se kao ovalni oblici, pridruženi entitetu. Imaju naziv, entitet i domenu. Prepoznaju se kao imenice.
    *   **Veze**: definiraju odnos između entiteta. Imaju naziv, skup entiteta i stupanj. Prepoznaju se najčešće kao glagoli.

**(Slide 27: ER model - Kardinalnost)**
*   **Kardinalnost veze** opisuje koliko instanci jednog entiteta sudjeluje u vezi s instancama drugog entiteta (nijednom, jednom, više).
*   Za stvaranje ER modela potrebno je identificirati entitete, atribute, veze i kardinalnost veza iz opisa problema (Case-a).

**(Slide 28: Entiteti i atributi - Smjernice)**
*   Ponekad je teško odlučiti je li nešto entitet ili atribut jer su oba pojma često imenice i predstavljaju činjenice/objekte.
*   Smjernice: **Entiteti sadrže atribute**, atributi se ne sastoje od manjih dijelova. **Entiteti mogu imati veze** među sobom, atributi pripadaju entitetima.

**(Slide 29: Logički dizajn)**
*   **Logički model** opisuje strukturu baze podataka i služi kao most između konceptualnog i fizičkog modela.
*   Ključan je za detaljan plan strukture baze, optimizaciju, integritet i usklađivanje s poslovnim zahtjevima.
*   Dodaje detalje konceptualnom modelu: specificira **tipove podataka i ograničenja**.
*   **Komponente logičkog modela**:
    *   Entiteti i atributi: definiraju objekte i svojstva; logički model **identificira tipove podataka** za atribute.
    *   Veze: detaljnije opisuju povezanost, uključujući vrste veza (1:N, N:1, N:N) i ograničenja.
    *   **Primarni i strani ključevi**: ključni za uspostavljanje veza i integritet.
    *   Prilagođeni ER dijagrami (EER dijagram): prikazuju dodatne detalje poput ključeva i tipova podataka.

**(Slide 30: Izrada logičkog modela)**
*   Koraci izrade logičkog modela:
    1.  Identifikacija entiteta i veza (transformacija konceptualnog u logički).
    2.  **Normalizacija podataka**: ključan proces za **smanjenje redundancije** i osiguranje efikasnosti.
    3.  Definiranje atributa i ključeva: specifikacija detalja, **tipova podataka**, primarnih i stranih ključeva.
*   Alati: Microsoft Visio, MySQL Workbench, Lucidchart, Draw.io.

**(Slide 31: Fizički dizajn)**
*   **Fizički model** je **implementacija** logičkog modela.
*   Uključuje implementacijske detalje poput **indeksa, pohrane podataka** i mehanizama integriteta.

**(Slide 32: Projekt - Checkpoint 2)**
*   Drugi korak projekta je **Stvaranje relacijskog modela podataka**.
*   Potrebno je:
    *   Definirati proces.
    *   Definirati entitete, atribute, veze i kardinalnost veza.
    *   Nacrtati ER dijagram (konceptualni model).
    *   Nacrtati EER dijagram (logički model).
    *   Implementirati model u nekom DBMS (npr. MySQL).
    *   Učitati podatke u relacijsku bazu.

---

**(Slide 33: Naslov)**
*   **Naslov:** Skladišta podataka
*   **Potpis:** izv. prof. dr. sc. Goran Oreški, Fakultet informatike, Sveučilište Jurja Dobrile, Pula

**(Slide 34: Potreba za Skladištem podataka)**
*   Postoje **značajne razlike** u potrebama transakcijskog sustava i sustava za potporu odlučivanju.
*   Zbog toga **ne možemo koristiti samo relacijski model podataka** transakcijskog sustava za naprednu analizu i odlučivanje.
*   Potrebno je **iskoristiti podatke za potporu odlučivanju**.
*   Podaci dolaze iz **različitih izvora** unutar i izvan organizacije.
*   Cilj je **integracija podataka u jedinstvenu bazu**.
*   Ta baza mora biti **modelirana u skladu s ciljem** – olakšati postavljanje upita menadžerima.

**(Slide 35: Definicija Skladišta podataka)**
*   Nekoliko klasičnih definicija:
    *   Bill Inmon: "Skladište podataka jest **subjektno orijentiran, integriran, postojan i vremenski različit** skup podataka koji služi kao potpora odlučivanju."
    *   Ralph Kimball: "Kopija transakcijskih podataka **specijalno strukturirana za upite i analize**."
    *   Barry Devlin: "Jedinstven, kompletan i dosljedan repozitorij podataka pribavljen iz raznih izvora i **predstavljen krajnjem korisniku na razumljiv način**."

**(Slide 36: Karakteristike Skladišta podataka)**
*   **Subjektno orijentiran**: podaci su organizirani po poslovnim temama (npr. prodaja, kupci, proizvodi).
*   **Integriran**: podaci su prikupljeni iz različitih, ponekad nekonzistentnih, izvora i integrirani u jedinstven repozitorij.
*   **Postojan (Non-volatile)**: podaci se ne mijenjaju niti brišu nakon što su učitani. Dodaju se novi podaci. Sadrži **povijesne podatke**.
*   **Vremenski različit (Time-variant)**: podaci u skladištu predstavljaju promjene kroz vrijeme. Svaka struktura u skladištu podataka ima element vremena (npr. datum).

**(Slide 37: Načini implementacije DW)**
*   Postoje dva glavna pristupa implementaciji skladišta podataka:
    *   **Top-down** (Bill Inmon): Prvo se gradi centralno, poduzećno skladište podataka, a zatim se iz njega izdvajaju područna skladišta (data marts).
    *   **Bottom-up** (Ralph Kimball): Prvo se grade područna skladišta podataka za specifične poslovne procese, a zatim se ona integriraju.
*   Svaki pristup ima prednosti i nedostataka (vrijeme izrade, održavanje, trošak, integracija). Izbor ovisi o slučaju.

**(Slide 38: Uvod u Dimenzijski model podataka)**
*   Relacijski model nije prikladan za skladišta podataka zbog potrebe za brzim, analitičkim upitima.
*   Koristimo **Dimenzijski model podataka**.
*   **Prednosti** dimenzijskog modela: standardizacija i pohranjivanje povijesnih podataka.
*   Omogućava **razumljivost podataka poslovnim korisnicima** i **brze performanse upita**.
*   Glavna **razlika** od normaliziranih relacijskih modela je **način organizacije i pohrane** podataka, iako se koriste isti podaci. Normalizirani modeli su prekomplicirani za BI upite.

**(Slide 39: Dimenzijsko razmišljanje)**
*   **Dimenzijsko razmišljanje** je razmišljanje o poslovanju kroz **različite kontekste (dimenzije)** koje utječu na rezultat, pogotovo na kontekste bitne u odlučivanju.
*   Kontekst ovisi o problemu. Dimenzije mogu, ali ne moraju odgovarati entitetima iz relacijskog modela.
*   Mogu se izvući ili **generirati** iz transakcijskih podataka.
*   Primjeri dimenzijskog razmišljanja za kafić (prodaja po vremenu, proizvodu, kupcu) i e-trgovinu (prodaja po izvoru posjetitelja, demografiji, povijesti kupnje).
*   Cilj je usredotočiti se na elemente koji značajno utječu na cilj, identificirati kontekst i definirati granicu. Što više podataka/konteksta uključimo, analize mogu biti detaljnije.

**(Slide 40: Koraci u procesu dizajna DW)**
*   Proces dizajna dimenzijskog modela obuhvaća 4 koraka:
    1.  **Odabrati poslovni proces**: Dnevne aktivnosti podržane od OLTP sustava; definirati potrebe korisnika.
    2.  **Odabrati granularnost tablice činjenica**: Razina detalja; najniža razina informacija za svaku tablicu. Preporuka je najniža granularnost (npr. individualne transakcije).
    3.  **Definirati dimenzije**: Pružaju **kontekst** poslovnom procesu; opisuju mjeru (Tko? Što? Gdje? Kada?); moraju biti razumljive poslovnim korisnicima; definirati atribute i hijerarhije; najčešće 1:M veza na tablicu činjenica; dodati dimenziju vrijeme.
    4.  **Definirati mjere (činjenice)**: Poslovne mjere; **kvantitativan** tip podataka; pohrana u **tablicu činjenica**; predmet interesa odlučivanja.

**(Slide 41: Elementi dimenzijskog modela)**
*   Glavni elementi dimenzijskog modela su **tablica činjenica** i **dimenzije**.
*   **Tablica činjenica (fact table)**: Pohranjuje **mjere** poslovnog procesa. To su **kvantitativni** podaci (pošiljke, prihodi, rashodi, plaćanja). Centralna tablica s velikim brojem zapisa. Cilj je najniža razina granularnosti. Često je (gotovo) normalizirana.
*   **Dimenzijska tablica (dimension table)**: Daje **kontekst** mjerama. **Kvalitativan** tip podataka. Pridružena tablici činjenica (veza **1:M**). Često manje veličine. **De-normalizirana** zbog lakše obrade analitičkih upita i čitljivosti. Atributi doprinose kvaliteti analize.

**(Slide 42: Struktura Tablice činjenica i Dimenzijske tablice)**
*   **Tablica činjenica**: Sadrži **tehnički (surogat) ključ** kao primarni ključ. Sadrži **veze na tablice dimenzija** (strani ključevi koji su PK-ovi dimenzija). Sadrži **mjere**.
*   **Dimenzijska tablica**: Sadrži **tehnički (surogat) ključ** kao primarni ključ. Sadrži **prirodni ID** (šifra iz izvornog sustava). Sadrži **atribute** (Naziv, Tip, Linija, Pakiranje itd.). Atributi dimenzije daju kontekst.

**(Slide 43: Implementacija dimenzijskog modela)**
*   Dimenzijski model se može implementirati u **relacijskim bazama (star shema)** ili **multidimenzijskim bazama (OLAP kocke)**.
*   **Star shema**: Tablica činjenica u središtu, dimenzijske tablice (de-normalizirane) radijalno povezane 1:M.
*   **Snowflake shema**: Varijanta star sheme gdje su neke dimenzije normalizirane, stvarajući potporne dimenzije povezane 1:M.

**(Slide 44: Pretvorba normaliziranog modela u dimenzijski)**
*   Transakcijski sustavi se temelje na **normaliziranim modelima** (tipično 3NF), dok dimenzijski model podrazumijeva **de-normalizirani model**. De-normalizacija poboljšava performanse.
*   Koraci transformacije (ponavljanje):
    1.  Odabrati poslovni proces (proučiti model TS, fokus na područje, imati ideju mjera).
    2.  Odabrati granularnost (najniža razina).
    3.  Definirati dimenzije (razumljive, korisne, atributi, hijerarhije, transformacije kvantitativnih, vrijeme).
    4.  Definirati mjere (tablica činjenica - asocijativni entiteti u ER, kvantitativne vrijednosti, više mjera moguće).
*   **Asocijativni entiteti** u ER dijagramu (kod M:N ili ternarnih veza) često odgovaraju **tablicama činjenica** u dimenzijskom modelu. Sadrže vlastiti ID i dodatne atribute.

**(Slide 45: Projekt - Checkpoint 3 (Dio 1))**
*   Treći korak projekta je **Stvaranje dimenzijskog modela podataka**.
*   Potrebno je:
    *   Pronaći u skupu podataka **mjeru** koja će se nalaziti u tablici činjenica (kvantitativan podatak ili tablica činjenica bez činjenica).
    *   Pronaći **5 različitih dimenzija** u skupu podataka (kvalitativni podaci).
    *   Pronaći ili definirati **hijerarhije** u dimenzijskim tablicama (2-3 hijerarhije u 2 dimenzije).
    *   Napraviti **star shemu** (ili snowflake).

---

**(Slide 46: Naslov)**
*   **Naslov:** Dimenzijski model podataka (Napredno)
*   **Potpis:** izv. prof. dr. sc. Goran Oreški, Fakultet informatike, Sveučilište Jurja Dobrile, Pula

**(Slide 47: Poboljšanje dimenzijskog modela)**
*   Cilj je **poboljšati efikasnost i funkcionalnost** dimenzijskog modela.
*   Prvo se dizajnira osnovni model, a zatim se poboljšava primjenom naprednih tema.

**(Slide 48: Surogat (tehnički) ključevi)**
*   **Surogat ključevi** se uvode u **sve tablice** dimenzijskog modela.
*   To su **cijeli brojevi (sekvence)**.
*   Originalni (produkcijski) ključevi se zadržavaju radi veze na izvorne podatke.
*   Surogat ključevi **ne smiju biti "pametni"** niti kompozitni. Ne smiju biti povezani s produkcijskim ključevima.
*   Surogat ključevi dimenzija koriste se za **vezu prema tablici činjenica**.
*   Postoji **više razloga za uvođenje surogat ključeva** (npr. neovisnost o izvornom sustavu, efikasnije spajanje, podrška za SCD Tip 2).

**(Slide 49: Napredna svojstva dimenzijskih tablica)**
*   Uključuju: **usklađene dimenzije, sporo mijenjajuće dimenzije, degenerirane dimenzije, mini-dimenzije, kompozitne dimenzije, heterogene dimenzije**.

**(Slide 50: Usklađene dimenzije (Conformed Dimensions))**
*   To su dimenzijske tablice koje se **pojavljuju u više dimenzijskih modela** (ili područnih skladišta - data marts).
*   Vrlo su bitne jer **omogućavaju prijelaz i integraciju** između različitih područnih skladišta.
*   Osiguravaju **konzistentnu reprezentaciju podataka** i smanjuju redundanciju.
*   Važne su kod bottom-up pristupa implementaciji DW.

**(Slide 51: Sporo mijenjajuće dimenzije (Slowly Changing Dimensions - SCD))**
*   Odnosi se na atribute dimenzije koji se **mijenjaju kroz vrijeme**.
*   Cilj je **praćenje povijesti i promjena** u dimenzijama.
*   Postoji više pristupa (tipova): **Tip 1, 2, 3, 4** i **hibridni**.
    *   **Tip 1**: Stara vrijednost se **prepisuje**. Povijest se gubi.
    *   **Tip 2**: Dodaje se **novi zapis** u dimenziju s novom vrijednošću i novim surogat ključem. Stari zapis dobiva datum kraja valjanosti. **Čuva se povijest**. Zahtijeva više prostora i složeniji ETL. Idealno za analizu trenutnih vs. povijesnih podataka.
    *   **Tip 3**: Dodaje se **novi atribut** u dimenziju za pohranu jedne prethodne vrijednosti. Čuva se ograničena povijest.
    *   **Tip 4**: Koristi se **zasebna povijesna tablica**. Glavna dimenzija drži trenutno stanje, a druga tablica povijest.
    *   **Hibridni Tip 1**: Proširenje Tipa 3; dodaju se **novi atributi** za pohranu povijesnih vrijednosti. Za redovite i predvidive promjene.

**(Slide 52: Degenerirane dimenzije (Degenerated Dimensions))**
*   To su atributi koji imaju **svojstva dimenzijskog ključa**, ali **ne postoji odgovarajuća dimenzijska tablica**.
*   Pohranjuju se **izravno u tablici činjenica**.
*   Korisne su za **grupiranje zapisa** (npr. broj narudžbe, broj računa).

**(Slide 53: Potporne dimenzije i Mini-dimenzije)**
*   **Potporne dimenzije (Outrigger Dimensions)**: Referenciraju se iz druge dimenzije, a ne iz tablice činjenica. Povezane su s **Snowflake shemom**. Iznimka, a ne pravilo.
*   **Mini-dimenzije (Mini-Dimensions)**: Kod dimenzija s velikim brojem atributa, **logički povezani atributi** se odvajaju u posebnu mini-dimenziju.
*   Mini-dimenzije se spajaju s tablicom činjenica.
*   Njihova svrha je **ubrzati pretraživanje** podataka, posebno kod "monstruoznih" dimenzija.

**(Slide 54: Kompozitne (Junk) i Heterogene dimenzije)**
*   **Kompozitne dimenzije (Junk Dimensions)**: Atributi **niske kardinalnosti** (npr. oznake Da/Ne, statusi) premještaju se iz tablice činjenica ili dimenzija u posebnu dimenziju. Za razliku od mini-dimenzija, atributi u junk dimenziji **nisu logički povezani**.
*   **Heterogene dimenzije (Heterogeneous Dimensions)**: Kombiniraju različite, ali **logički slične entitete** (npr. hrana, posuđe, piće u dimenziji Proizvodi) u jednu dimenziju. Imaju zajednički atribut u glavnoj dimenziji i opcionalne atribute u zasebnim tablicama. Potrebno je pronaći ravnotežu.

**(Slide 55: Napredna svojstva tablica činjenica)**
*   Uključuju: **modeli činjeničnih tablica, tablica činjenica bez činjenica, unakrsni pregled (drill across), pravovremenost podataka**.

**(Slide 56: Modeli činjeničnih tablica)**
*   Tri glavna modela:
    *   **Transakcijske (Transactional)**: Fokusirane na **pojedinačne događaje/transakcije**. Vrlo detaljne. Najčešće korišteni model.
    *   **Periodička snimka stanja (Periodic Snapshot)**: Bilježe **stanje podataka u određenim intervalima**. Pružaju periodični pregled, korisne za **analizu trendova**.
    *   **Akumulirajuća snimka stanja (Accumulating Snapshot)**: Prate **napredak procesa od početka do kraja**, ažurirajući status istog reda dok prolazi kroz faze.
*   Primjena ovisi o procesu i slučaju.

**(Slide 57: Tablica činjenica bez činjenica (Factless Fact Table))**
*   Modelira **postojanje događaja**, a ne kvantitativnu mjeru.
*   Može imati mjeru s vrijednošću 1 ili 0/1 ili uopće nemati mjere.
*   Može se koristiti za analizu **što se nije dogodilo** (npr. koji studenti nisu upisali kolegij).

**(Slide 58: Unakrsni pregled (Drill Across))**
*   Predstavlja **upit koji spaja podatke iz više tablica činjenica**. Omogućuje analizu povezanih, ali različitih poslovnih procesa.

**(Slide 59: Pravovremenost podataka)**
*   Odnosi se na upravljanje podacima koji dolaze kasno.
*   **Kasno dolazeće činjenice**: Utječu na prethodna izvješća. Potrebno pronaći odgovarajuće dimenzijske zapise (SCD Tip 2) i unijeti novi zapis u tablicu činjenica.
*   **Kasno dolazeće dimenzije**: Unosi se novi zapis u dimenzijsku tablicu (s vremenom nastanka), ažuriraju se svi kasniji zapisi (SCD Tip 2) i mijenjaju veze u činjeničnoj tablici za relevantno razdoblje.

**(Slide 60: Projekt - Checkpoint 3 (Dio 2))**
*   Nastavak Checkpointa 3:
    *   Definirati **jednu degeneriranu dimenziju**.
    *   Uključiti **napredne mogućnosti** izvedbe dimenzijskog modela (sporo mijenjajuće dimenzije, različite izvedbe dimenzijskih tablica).

---

**(Slide 61: Naslov)**
*   **Naslov:** ETL proces
*   **Potpis:** doc. dr. sc. Goran Oreški, Fakultet informatike, Sveučilište Jurja Dobrile, Pula / izv. prof. dr. sc. Goran Oreški, Fakultet informatike, Sveučilište Jurja Dobrile, Pula - *Napomena: Izvor 23 navodi "doc. dr. sc.", ostali noviji navode "izv. prof. dr. sc."*

**(Slide 62: Punjenje i osvježavanje DW)**
*   Jednom stvoren dimenzijski model, potrebno ga je **puniti podacima** iz transakcijskog sustava.
*   To je **ETL proces**.
*   Specifičan je za svaku organizaciju i sustav.

**(Slide 63: ETL proces - Koraci)**
*   **ETL** je akronim za:
    *   **E**kstrakcija (Izdvajanje)
    *   **T**ransformacija
    *   **L**oading (Punjenje/Učitavanje)
*   Svaki korak ima svoje izazove.
*   Proces: Podaci iz Izvora (1, 2, 3) se Izdvajaju, idu u Pripremno područje (Staging Area), tamo se Transformiraju, te na kraju Učitavaju u Skladište podataka.

**(Slide 64: Izdvajanje podataka (Extraction))**
*   Bitan aspekt je briga o **transakcijskom (izvorišnom) sustavu**.
*   **Produkcijski sustav ne smije biti ugrožen** prikupljanjem podataka za skladište podataka.
*   Treba paziti da se podaci ne mijenjaju/izgube, da se konfiguracija izvora ne mijenja previše, i na performanse (zaključavanje) izvornog sustava tijekom izdvajanja.
*   Izdvajanje se odvija **periodično**, pozadinskim procesom.

**(Slide 65: Pripremno područje (Staging Area))**
*   **Pripremno područje** je prostor izvornih podataka za **transformaciju i čišćenje**.
*   To je kopija transakcijskog sustava.
*   Korisnici nemaju pristup pripremnom području, niti se mogu postavljati upiti na podatke tamo.
*   Iz pripremnog područja se puni skladište podataka.

**(Slide 66: Načini izdvajanja podataka)**
*   **Potpuno (Initial Load)**: Prvo izdvajanje; obuhvaća sve dostupne podatke. Često manje komplicirano od ažuriranja. Zahtjeva posebnu verziju ETL procesa.
*   **Djelomično (Inkrementalna nadopuna)**: Ažuriranje; dodaje samo podatke koji su se promijenili od zadnjeg ETL-a. Frekvencija ovisi o poslovnom procesu (dnevno, real-time). Kompleksniji proces od punjenja iznova.

**(Slide 67: Detekcija promjena (Change Data Capture - CDC))**
*   Sposobnost detektiranja promijenjenih podataka u izvorišnom sustavu naziva se **Change Data Capture (CDC)**.
*   CDC tehnike:
    *   **Dodavanje vremenske oznake** u izvorni sustav: Jednostavno, ali zahtijeva izmjene izvora.
    *   **Razlika snimki stanja**: Uspoređuju se podaci sa snimkom iz prethodnog ažuriranja. Zahtijeva dosta resursa i vremena, ali pronalazi sve promjene.
    *   **Aplikacijsko bilježenje promjena**: Aplikacije bilježe promjene na posebno mjesto. Zahtijeva dosljednost aplikacijskog razvoja.
    *   **Korištenjem okidača baze podataka**: Triggers u bazi bilježe promjene. Potrebno ih je oprezno koristiti.
    *   **Korištenje dnevnika transakcija (Transaction Logs)**: Koriste se dnevnici DBMS-a. Izvlačenje podataka zahtijeva poseban algoritam i sinkronizaciju s ETL-om.

**(Slide 68: Usporedba CDC tehnika)**
*   Različite CDC tehnike imaju različit utjecaj na izvorišnu bazu, aplikacije, složenost implementacije, evidenciju povijesti i performanse izvornog sustava.

**(Slide 69: Transformacija (Transformation))**
*   Drugi korak ETL procesa. Izvodi se u **pripremnom području**.
*   Transformacija podrazumijeva: **analizu podataka, čišćenje podataka, transformaciju u odgovarajuću strukturu za dimenzijski model**.
*   Operacije se izvršavaju slijednim redoslijedom (pipelining).

**(Slide 70: Čišćenje podataka (Data Cleaning))**
*   Čišćenje podataka je ključno za **kvalitetu podataka** u skladištu.
*   Bitne karakteristike kvalitete: **ispravnost, nedvosmislenost, konzistentnost, potpunost**.
*   Moguće greške: reprezentacijske, duplikati, nedostajuće vrijednosti, netočne vrijednosti, narušen referencijalni integritet, kontradikcije.
*   **Testovi kvalitete (Quality Screens - QS)** su testovi u ETL procesu koji se javljaju ako podaci ne prođu provjeru.
*   **Revizorska dimenzija (Audit Dimension)**: Dodatna dimenzija u tablici činjenica s metapodacima o kvaliteti i ETL procesiranju svakog zapisa.

**(Slide 71: Transformacija u strukturu DM)**
*   Uključuje:
    *   Izgradnju dimenzija (uklanjanje duplikata, implementacija mehanizama SCD-a).
    *   **Generiranje surogat ključeva**.
    *   Izgradnju tablice činjenica (povezivanje s dimenzijama).

**(Slide 72: Punjenje (Loading))**
*   Nakon transformacije, podaci se pune u dimenzijski model.
*   Punjenje je moguće **odjednom (bulk)** ili **zapis po zapis**. Bulk punjenje je vremenski manje zahtjevno.
*   Akcije prilikom punjenja: zapise treba **dodati, izmijeniti ili brisati**.

**(Slide 73: Real-time skladišta podataka)**
*   Nastojanje da se vremensko kašnjenje skladišta smanji na minimum.
*   Izazovi: izmjene ETL procesa (mini obrade), interakcija postojećih i novih zapisa.

**(Slide 74: Projekt - Checkpoint 4)**
*   Četvrti korak projekta je **punjenje dimenzijskog modela podataka**.
*   Potrebno je **napuniti skladište podataka iz barem 2 izvora**.
*   Provesti **ETL proces**.

---

**(Slide 75: Naslov)**
*   **Naslov:** OnLine Analytic Processing
*   **Potpis:** izv. prof. dr. sc. Goran Oreški, Fakultet informatike, Sveučilište Jurja Dobrile, Pula

**(Slide 76: OLAP)**
*   **OLAP (OnLine Analytic Processing)** podržava jednostavnu **analizu multi-dimenzijskih podataka**.
*   To je **pristup, tehnike, alati ili metoda**.
*   Korisnik nije ograničen na standardne izvještaje, već **može sam kreirati nove**.
*   U kontekstu ovog kolegija, OLAP podrazumijeva **reporting i visualization tool**.
*   Korisniku je dostupno **grafičko sučelje**.
*   Korisnici su poslovni korisnici, analitičari, menadžeri – **nije potrebno znanje programskih jezika**.
*   Rezultati su **grafički**.
*   Tipični upiti: multi-dimenzijski upiti, usporedbe, top vrijednosti.

**(Slide 77: OLAP operacije)**
*   Tipične OLAP operacije na multidimenzijskim podacima (kocki):
    *   **Slice and dice**: Selekcija i projekcija.
    *   **Drill-down**: Spuštanje niz hijerarhiju, dodavanje dimenzija.
    *   **Roll-up**: Uspinjanje uz hijerarhiju, redukcija dimenzija.
    *   **Pivot**: Rotiranje kocke, promjena redoslijeda dimenzija.
    *   **Drill across**: Uključivanje više tablica činjenica.

**(Slide 78: FASMI - Svojstva OLAP alata)**
*   OLAP alat mora zadovoljiti FASMI svojstva:
    *   **F**ast (Brzina): Većina upita unutar 5 sekundi.
    *   **A**nalysis (Analiza): Podržava poslovnu logiku i statističku analizu, ad-hoc upiti bez programiranja.
    *   **S**hared (Dijeljenje): Sigurnosni zahtjevi.
    *   **M**ultidimensional (Multi-dimenzionalnost): Podržava multidimenzionalni pogled, dimenzije i hijerarhije.
    *   **I**nformation (Informacije): Obrađuje velike količine podataka.

**(Slide 79: Metapodaci (Metadata))**
*   **Metapodaci** su "podaci o podacima".
*   Kategorije: poslovni, tehnički, operacijski metapodaci.
*   Uloga: pomažu u lociranju sadržaja DW, koriste ih alati za upite, transformaciju i izradu izvješća.

**(Slide 80: Agregacije (Aggregations))**
*   **Temeljna tehnika za postizanje veće brzine** u OLAP sustavima.
*   Ideja: **unaprijed izračunati agregirane podatke**.
*   Troši se procesorsko vrijeme i prostor na disku unaprijed (tijekom ETL procesa, faze punjenja).
*   Agregirani podaci pohranjuju se u posebnu tablicu.
*   **Procesiranje kocke** je osvježavanje sadržaja kocke i agregatnih tablica.
*   Agregirana tablica činjenica pohranjuje podatke niže granularnosti agregirane na više razine hijerarhija dimenzija.

**(Slide 81: MDX upitni jezik)**
*   **MDX (Multidimensional EXpressions)** je upitni jezik za rad s multi-dimenzijskim podacima. Razvio ga je Microsoft.
*   Osnovni element je **kocka** (tablica činjenica + pripadajuće dimenzije). Postoji posebna dimenzija "Mjere".
*   Glavna naredba za dohvat podataka je SELECT.

**(Slide 82: Arhitektura OLAP sustava)**
*   Dvije glavne arhitekture:
    *   **MOLAP (Multidimensional OLAP)**: Podaci su spremljeni u **multi-dimenzijsku kocku**. Automatsko popunjavanje agregata. **Prednosti**: dobre performanse (brzina), kompleksne kalkulacije. **Nedostatci**: potencijalno limitirana količina podataka, tehnologija može biti skupa.
    *   **ROLAP (Relational OLAP)**: Podaci spremljeni u **relacijskoj bazi podataka**. Potreban je sloj metapodataka za mapiranje tablica u dimenzije. **Prednosti**: podržava velike količine podataka, koristi funkcionalnosti RBP. **Nedostatci**: performanse upita mogu varirati, generira kompleksan SQL.
    *   Postoji i **HOLAP (Hybrid OLAP)** koji kombinira MOLAP i ROLAP.

**(Slide 83: Projekt - Checkpoint 5)**
*   Peti korak projekta je **korištenje OLAP alata** za analizu i vizualizaciju napunjenog skladišta podataka.

---

**(Slide 84: Naslov)**
*   **Naslov:** Skladišta podataka i rudarenje podataka
*   **Potpis:** izv. prof. dr. sc. Goran Oreški, Fakultet informatike, Sveučilište Jurja Dobrile, Pula

**(Slide 85: DW kao temelj za Data Mining)**
*   Skladišta podataka služe za upite i analizu **povijesnih podataka** koristeći OLAP alate. Ovo je područje **Deskriptivne analitike**.
*   Međutim, DW može imati i širu primjenu – biti **temelj za rudarenje podataka (Data Mining - DM)**.
*   Primjeri razlika: DW/OLAP odgovara na "Koliko je iznosila prodaja u 2018?", dok DM može odgovoriti na "Koliko će iznositi prodaja u 2025?".

**(Slide 86: Ograničenja DW i potreba za DM)**
*   Ograničenja samo DW/OLAP:
    *   Velike količine podataka (data rich information poor situation).
    *   Analiza ovisi o poslovnom korisniku, odluka se često temelji na intuiciji/ekspertnom znanju.
    *   Nemoguće je obraditi podatke "ručno" bez pomoći alata.
*   **Rješenje je rudarenje podataka** – alati koji sami pronalaze znanje unutar podataka.

**(Slide 87: Rudarenje podataka (Data Mining))**
*   **Definicija**: "Istraživanje i analiza velikih količina podataka u nastojanju otkrivanja smislenih obrazaca i pravila." (Berry i Linoff, 2004.).
*   **Motivacija**: Velika količina podataka i pronalaženje **skrivenih uzoraka**.

**(Slide 88: KDD proces i pozicija DM)**
*   Rudarenje podataka je **korak u širem KDD procesu** (Knowledge Discovery in Databases).
*   U okviru Poslovne analitike, skladišta podataka su primarno vezana uz **Deskriptivnu analitiku**, dok je rudarenje podataka vezano uz **Prediktivnu i Preskriptivnu analitiku**. BI (OLAP) je dio Deskriptivne, a DM je dio Napredne analitike (Prediktivne/Preskriptivne).

**(Slide 89: Zadaci rudarenja podataka)**
*   Zadaće DM se dijele u dva tipa:
    *   Generiranje **deskriptivnih modela**: Opisuju generalna svojstva podataka, pronalaze **uzorke** koji mogu biti **interpretirani** od poslovnih korisnika. Cilj je razumijevanje odnosa između atributa. (Nenadzirano učenje).
    *   Generiranje **prediktivnih modela**: Koriste podatke za **stvaranje predikcije budućih događaja**. (Nadzirano učenje).

**(Slide 90: Načini učenja iz podataka)**
*   Dva načina učenja:
    *   **Nadzirano učenje (Supervised Learning)**: Učenje predviđanja **izlazne varijable** čije su vrijednosti **poznate na trening skupu** podataka. Cilj je naučiti "pravila" za vrednovanje budućih primjera. Rezultat su prediktivni modeli. Primjeri: Klasifikacija, Regresija.
    *   **Nenadzirano učenje (Unsupervised Learning)**: **Vrijednosti izlazne varijable nisu poznate**. Cilj je pronalazak **skrivenih uzoraka** i strukture u podacima (grupiranje sličnih objekata). Rezultat su deskriptivni modeli. Primjeri: Klasteriranje, Asocijativna pravila.

**(Slide 91: Tehnike rudarenja podataka - Prikaz)**
*   Neke od tehnika DM spomenutih u izvorima: Klasifikacija, Regresija, Klasteriranje, Asocijativna pravila, Detekcija anomalija.

**(Slide 92: Klasifikacija (Classification))**
*   Zadatak: **Identifikacija kojoj klasi (kategoriji) nova opservacija pripada**.
*   Temelji se na **trening skupu** s opservacijama čije su klase **unaprijed poznate**.
*   Primjeri primjene: prikaz postova na Facebooku ovisno o interesima, preporuke na Netflixu, prepoznavanje govora.

**(Slide 93: Regresija (Regression))**
*   Slično kao klasifikacija, ali je **izlazna varijabla kontinuirana** vrijednost.
*   Cilj je stvoriti model koji najbolje opisuje odnos varijabli.
*   Primjer: Troše li kućanstva s visokim prihodom više električne energije? Ulazne varijable: prihod; Izlazna varijabla: potrošnja.
*   Modeli: linearna regresija, polinomna regresija.
*   Validacija modela: podjela na trening/test skup, mjere validacije (npr. MSE).

**(Slide 94: Klasteriranje (Clustering))**
*   **Grupiranje fizičkih ili apstraktnih objekata u klase sličnih objekata**.
*   **Klaster** je podskup objekata koji su **"slični"** ili gdje je udaljenost unutar klastera manja nego izvan.
*   Cilj: pomoć korisnicima da razumiju **"prirodno" grupiranje** ili strukturu u podacima. Pomaže u razumijevanju skupa podataka.
*   Nenadzirano učenje. Broj klastera i njihovo značenje nisu poznati unaprijed.
*   Vrste klasteriranja: particijsko (nepovezane grupe), hijerarhijsko (povezanost, stablo). K-means je primjer.

**(Slide 95: Asocijativna pravila (Association Rules))**
*   Analiza "košarice proizvoda".
*   Cilj: pronaći **sva pravila koja povezuju prisutnost jednog skupa artikala s drugim** u transakcijama.
*   Primjer: "80% ljudi koji kupe kruh kupe i mlijeko".
*   Pogodna za pronalaženje **relacijskih odnosa između više varijabli**.
*   Cilj je pronalazak **učestalih uzoraka**.
*   Primjena: košarica proizvoda, dizajn kataloga, web log analiza, detekcija prijevara, cross-marketing.
*   Asocijativno pravilo: X => Y (AKO-ONDA), gdje su X (antecedent) i Y (consequent) disjunktni skupovi.
*   Snaga pravila mjeri se prema **signifikantnosti (support)** (frekvencija pravila u transakcijama) i **pouzdanosti (confidence)** (postotak transakcija s Y ako sadrže A).
*   Postupak: pronalazak čestih uzoraka (min. support), generiranje pravila iz čestih uzoraka (min. confidence).

**(Slide 96: Detekcija anomalija (Anomaly Detection))**
*   **Identifikacija netipičnih podataka (vršne vrijednosti)** čije su karakteristike značajno različite od ostatka skupa.
*   Primjena: detekcija prijevara (kreditne kartice, telekomunikacije), neovlašteni pristupi, procesiranje slika, pronalaženje loših podataka. Može se koristiti pri predprocesiranju.
*   Primjeri anomalija: elementi drugih klasa, podaci daleko od centra distribucije, greške u prikupljanju.
*   Može se koristiti nadzirano (s oznakama), polu-nadzirano (oznake samo za redovne) ili nenadzirano (bez oznaka) učenje. Nenadzirano se temelji na pretpostavci da su anomalije rijetke.
*   Rezultat detekcije: da/ne (klasifikacija) ili **vrijednost anomalije (score)** (primjeri se mogu rangirati).
*   Postupak: obrada podataka (predprocesiranje), trening modela, korištenje modela.

---

**(Slide 97: Zaključak i Projekt)**
*   Pokrili smo osnove poslovne inteligencije, transakcijske sustave, dizajn baza podataka, skladišta podataka (modeliranje, napredne teme, ETL, OLAP) i rudarenje podataka (tehnike).
*   Sve ovo primjenjujemo u sklopu projekta kroz nekoliko checkpointa.
*   **Checkpoint 1**: Odabir i analiza podataka.
*   **Checkpoint 2**: Stvaranje relacijskog modela podataka (za TS).
*   **Checkpoint 3**: Stvaranje dimenzijskog modela podataka (za DW).
*   **Checkpoint 4**: Punjenje dimenzijskog modela podataka (ETL proces).
*   **Checkpoint 5**: Korištenje OLAP alata (analiza/vizualizacija).

---

Nadam se da ova skripta pokriva sve ključne točke iz priloženih prezentacija na detaljan i strukturiran način.
