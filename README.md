# Thoraxkirurgian laaturekisterit

Yksi versionhallittu kehitysprojekti **ruokatorvi- ja keuhkokirurgian vakioraportoinnin HTML-demoille**. Projekti ei sisällä oikeita potilastietoja eikä toteuta varsinaista potilasrekisteriä.

## Avaa demot

- [Yhteinen etusivu](index.html)
- [Ruokatorvikirurgian raportointi](esofagus/index.html)
- [Keuhkokirurgian raportointi](keuhko/index.html)

Raporttien samat neljä pääotsikkoa ovat **Toiminta, Turvallisuus, Ennuste ja Onkologinen laatu**. Demosisällöt perustuvat synteettiseen aineistoon, eivät minkään yksikön toteutuneisiin tuloksiin.

## Kehitysperiaate

Kukin raportti on yksi HTML-tiedosto (`esofagus/index.html` ja `keuhko/index.html`). Kun raporttia muutetaan, päivitetään sama tiedosto; uudet versiot eivät ole erillisiä HTML-kopioita. Git säilyttää muutoshistorian. Muutokset voi tehdä omissa haaroissa ja hyväksyä Pull Requestilla ennen julkaisua.

Vakioraporteissa keskitytään olennaisiin mittareihin. Monimutkaiset ristiintaulukoinnit ja erikoissuodattimet on tarkoitus käsitellä erikseen kehitettävässä analytiikassa. Synteettinen data on mukana demon tekniseen testaukseen.

## Julkaisu GitHubissa

**Suositeltu etärepositorion nimi:** `thoraxkirurgian-laaturekisterit`  
**Projektin nimi:** Thoraxkirurgian laaturekisterit

1. Luo GitHubissa uusi tyhjä repositorio tällä nimellä. Älä valitse GitHubin luontivaiheessa erillistä README:tä, `.gitignore`-tiedostoa tai lisenssiä.
2. Jos kloonaat projektin valmiista Git-bundlesta (sisältää commit-historian), suorita:

   ```bash
   git clone thoraxkirurgian-laaturekisterit.git.bundle thoraxkirurgian-laaturekisterit
   cd thoraxkirurgian-laaturekisterit
   git remote remove origin
   git remote add origin https://github.com/OMA-TUNNUS/thoraxkirurgian-laaturekisterit.git
   git push -u origin main
   ```

   Vaihtoehtoisesti voit purkaa ZIP-paketin, avata puretun projektikansion ja ajaa:

   ```bash
   git init -b main
   git add .
   git commit -m "Aloita thoraxkirurgian laaturekisterit"
   git remote add origin https://github.com/OMA-TUNNUS/thoraxkirurgian-laaturekisterit.git
   git push -u origin main
   ```

3. GitHub Pages -julkaisu: `Settings → Pages → Deploy from a branch → main / (root)`. Kun Pages on käytössä, etusivu avaa molemmat raportit samalla osoitteella. Varmista julkaisun näkyvyysasetukset ennen ulkopuolisille jakamista.

## Rajaukset ja tarkistettavat asiat

- Älä lisää projektiin oikeita potilastietoja tai tunnistettavia potilastapahtumia.
- Osa mittareista on suunniteltuja jatkokehityksiä; kaikki tietolähteet ja koodivastaavuudet eivät ole validoituja.
- Keuhkokirurgian leikkausmenetelmä ja konversiot on tulkittava toimenpidetasolla, jotta molemminpuolisia kirjauksia ei lasketa kahdesti.
- PAD, kuolinpäivät, uusintatoimenpiteiden koodit ja seuranta edellyttävät tuotantorekisterissä omat lähdemäärittelynsä.
- Julkaistun version tulisi muuttua vasta hyväksytyn Git-muutoksen jälkeen.

## Projektin sisältö

```text
thoraxkirurgian-laaturekisterit/
├── index.html              # Etusivu
├── esofagus/index.html     # Ruokatorven raportointidemo
├── keuhko/index.html       # Keuhkon raportointidemo
├── README.md               # Käyttö ja kehitysohjeet
└── .gitignore
```
