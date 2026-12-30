KeeleSild – õpilaste koostöine eesti keele õpikeskkond
KeeleSild on veebipõhine interaktiivne õpikeskkonna prototüüp, mis toetab eri koolide õpilaste eesti keele kasutamist koostöiste ülesannete ja õpilasmentorluse kaudu.

🌉 Prototüüp: https://elisavetgol.github.io/keelesild/
💻 GitHubi repositoorium: https://github.com/ElisavetGol/keelesild
1. Probleem ja vajadus
Eesti keelt teise keelena õppival õpilasel ei pruugi olla piisavalt võimalusi kasutada eesti keelt tähenduslikes suhtlusolukordades koos eestikeelsete eakaaslastega. Üksnes sõnavara õppimisest ja testide lahendamisest ei piisa suhtlusjulguse ning koostööoskuste arendamiseks.

Projekt pakub välja juhendatud õpikeskkonna, kus eri koolide õpilased saavad harjutada eesti keelt praktiliste ülesannete kaudu. Koostöö on kavandatud õpetaja korraldatud õpipaarides, mitte juhusliku suhtlusena võõraste kasutajatega.
2. Projekti eesmärk
Luua ja katsetada KeeleSilla prototüüpi, mis ühendab tasemekohased õppematerjalid, suhtlusharjutused, õpilasmentorluse, ühise projekti, tagasiside ja refleksiooni üheks arusaadavaks õpiteekonnaks.

Oodatav õpitulemus on, et õppija saab valitud keeletasemele vastavate ülesannete abil harjutada eneseväljendust, küsimuste esitamist, vestluses osalemist ja koostööd.
3. Sihtrühmad ja rollid
- Õppija: kooliõpilane, kes õpib eesti keelt teise keelena ja soovib turvaliselt harjutada suhtlemist.
- Õpilasmentor / õpipartner: eesti keelt hästi valdav teise kooli õpilane, kes aitab vestlust juhtida, julgustab ja annab konstruktiivset tagasisidet.
- Õpetaja või koordinaator (kavandatav roll): loob õpipaarid, korraldab kohtumised, jälgib õppetegevusi ja tagab turvalise koostöö. Eraldi õpetajavaade ei ole praegu valmis.
Konkreetne vanuserühm, osalevad koolid ja õpipaaride moodustamise põhimõtted täpsustatakse projekti arendamise käigus.
4. Õpiteekonna kavandatud loogika
1. Õppija valib keeletaseme A1, A2, B1, B2 või C1.
2. Ta valib teema, tutvub õppematerjalidega ja teeb harjutusi.
3. Ta valmistab ette küsimused ning suhtlusülesande õpilasmentoriga.
4. Õpipaar täidab juhendatud ülesande või koostab ühise projekti.
5. Õppija saab tagasisidet, täiendab tööd ja reflekteerib oma õppimist.
Keeletasemed viitavad Euroopa keeleõppe raamdokumendi (CEFR) tasemetele. Prototüübi materjalid on näidised ja ei ole ametlik keeletaseme hindamine.
5. Prototüübis olemasolevad võimalused
- Õppija ja õpilasmentori eraldi näidisvaated.
- Keeletaseme A1–C1 valimine ning kuue teema õpieesmärkide kuvamine.
- Lühikesed õppetekstid, sõnavara ja enesekontrolli ülesanded.
- Minu õpilasmentor: õpipartneri ülevaade, ühise ülesande info, vestluseks valmistumine, tasemega seotud näidisküsimused, näidiskohtumised ja refleksioon.
- Ühisprojekt: kavandi koostamine ja näidisena mentorile esitamine.
- Õpilasmentori vaates projekti lugemine ja kirjaliku tagasiside andmine.
- Õppija tagasiside, edenemise ja saavutusmärkide vaatamine.
Need tegevused on interaktiivses demos simuleeritud. Teise päris kasutajaga andmevahetust ei toimu.
6. Piirangud ja edasine arendus
Prototüüp töötab GitHub Pagesis staatilise veebilehena. Demo andmed salvestatakse kasutaja enda veebilehitseja localStorage-isse; kasutajakontosid, andmebaasi, reaalajas vestlust ega tegelikku kohtumiste korraldamist veel ei ole.

Järgmistes arendusetappides on kavas:
- täiendada eri keeletasemete õppematerjale ja suhtlusülesandeid;
- arendada õpipartnerite ühistegevust ning tagasiside kriteeriume;
- kavandada õpetaja/koordinaatori töövaade;
- testida prototüübi arusaadavust ja kasutatavust;
- hinnata, millised tehnilised ja andmekaitselised nõuded on vajalikud päris koolikasutuseks.
Turvalisus: prototüüpi ei tohi sisestada päris õpilaste isikuandmeid. Tegelikus kasutuses peab alaealiste suhtlemine toimuma kooli korraldatud ja modereeritud keskkonnas.
7. Rühmatöö ja vastutajad
Rühmaliige	Roll ja ülesanded
Kristina Lotogoltseva	Õppesisu, dokumentatsioon ja pedagoogiline kavandamine
Jelizaveta Golubeva	Prototüübi arendamine / kujundus 
Roman Kin	Kasutajatestimine / esitlemine
Tabel täidetakse vastavalt rühma tegelikule tööjaotusele. Rollid võivad kattuda.
8. Töökorraldus ja tõendid
- GitHub Issues: Lisa link ülesannete loendile
- Projects / Kanban-tahvel: link lisatakse pärast tahvli loomist
- Projekti kirjeldus ja persoonad: lingid lisatakse pärast docs/ dokumentide loomist
- Kasutusstsenaariumid ja prototüübi visandid: lisatakse
- Kasutajatestimise tulemused ja muudatused: lisatakse pärast katsetust
- Kolme õppeaine õpitulemuste ja tõendite maatriks: lisatakse pärast õppeainete nõuete täpsustamist
- Vahekokkuvõte, retrospektiiv ja lõppkokkuvõte: lisatakse töö käigus
Dokumentatsioon ja GitHubi ülesanded peavad kajastama tegelikult tehtud tööd. Kavandatud tegevusi ei esitata juba toimunutena.
9. Tehniline info
- Tehnoloogiad: HTML, CSS ja JavaScript ühes index.html-failis.
- Avaldamine: GitHub Pages, haru main, kaust /(root).
- Fail README.md kirjeldab projekti; .nojekyll lülitab välja Jekylli töötlemise.
- KeeleSilla praegune versioon on õppeprojekt ja kontseptsiooni näidisprototüüp, mitte koolis kasutusvalmis infosüsteem.
