# Osoitetietojenmuutos-Showcase

Yritystietojen hallinta- ja päivitysalusta

Pilvipohjainen web-sovellus suomeksi ja englanniksi, joka tehostaa ja automatisoi yritysten perustietojen muutosten hallintaa. Sovellus on rakennettu kevyellä ja riippumattomalla arkkitehtuurilla hyödyntäen puhtaasti Pythonin omia vakiokirjastoja.

Ohjelma kokoaa tarkistuslistan ja kopioitavan tekstin yrityksen osoitteenmuutosta varten. Käyttäjä vie ilmoituksen itse vastaanottajan palveluun.

Yrityshaku lukee PRH:n avointa YTJ-dataa palvelimen kautta osoitteesta, joka on vakiona YTJ_API. Haku ei päivitä rekisteriä.

Suunnitelman linkit ovat kolmen tahon ohjesivuja. Ne on määritelty vakiossa LINKS. Yksi klikkaus avaa yhden välilehden. Pankki, vakuutus ja kumppanit eivät saa linkkiä, eikä heille lähde viestiä.

Mahdollisuus myös ladata päivitetyistä tiedoista yhteenveto-tiedosto. Tietoturvan kannalta lataus on hyvä tähän vaiheeseen. Yhteenveto syntyy juuri laaditusta suunnitelmasta ja jää vain käyttäjän laitteelle. Palvelin ei tallenna tiedostoa. Python-koodi ei näy selaimessa, ja sivulle tuleva teksti merkitään niin, ettei syöte muutu sivun koodiksi.

Tiedosto itsessään sisältää yrityksen tiedot: nimen, Y-tunnuksen, osoitteet ja yhteystiedot. Jos käyttäjä lähettää sen eteenpäin, hän päättää kenelle se menee. Sovellus ei suojaa sitä sähköpostia tai viestiä. Julkisella testisivulla samat tiedot kulkevat jo palvelimelle suunnitelmaa tehtäessä, mutta niitä ei jätetä talteen.

**Live-demo:** Avaa sovellus Renderissä [https://yritystenosoitteenvaihtopohja.onrender.com]
*Huom: Sovellus pyörii Renderin ilmaistilassa, joten ensimmäinen lataus voi kestää noin 10-30 sekuntia palvelimen herätessä lepotilasta.

Ratkaistu ongelma ja käyttötarkoitus:

Yritysten tietojen (esim. yhteystiedot, osoitteet, statusmuutokset) päivittäminen eri järjestelmiin on usein manuaalista ja virhealtista. Tämä alusta tarjoaa yhden käyttöliittymän ja palvelimella olevan käsittelylogiikan yrityksen osoitetietojen syöttämiseen, tarkistamiseen ja toimintasuunnitelman laatimiseen. CSV-tiedostoa voi tuoda kumppanitietoja varten. Selain ja palvelin vaihtavat tiedot JSONina. Ohjelma ei ole yleinen tiedostomuotojen muunnin eikä se lähetä ilmoitusta viranomaisille.

Tekninen toteutus (Zero-Dependency Architecture):

Sovellus on toteutettu ilman ulkoisia sovelluskehyksiä ja kolmannen osapuolen kirjastoja. Palvelin käyttää vain Pythonin standardikirjastoa, selain tavallista HTML:ää, CSS:ää ja JavaScriptiä. Näin riippuvuuksia ei ole ja HTTP-käsittely sekä syötteiden tarkistus ovat omassa koodissa. Ratkaisu on tarkoitettu pieneen palveluun, ei suorituskyvyn tai tietoturvan maksimointiin.


* **Backend ja palvelin.** Pythonin http.server on oma pieni HTTP-palvelin ja reititys. urllib hakee YTJ:n avointa dataa ja purkaa osoitteita. Kumpikin on standardikirjastoa.
* **Liiketoimintalogiikka.** logic.py erottaa käyttöliittymän ja tiedonkäsittelyn: selain lähettää pyynnön, palvelin tarkistaa tiedot ja palauttaa suunnitelman.
* **Tiedonkäsittely ja validointi.** json on selaimen ja palvelimen viesti, csv lukee tuotavan listan, re tarkistaa esimerkiksi Y-tunnuksen, io käsittelee CSV-tekstiä muistissa. pathlib on palvelimen tiedostopolkuja, ei validointia.
* **Tietoturva ja käyttöliittymän teksti.** html.escape estää käyttäjän syötteen päätymisen sivulle sellaisenaan, kun suunnitelman HTML kootaan. Se on yksi suojaus, ei koko tietoturva.
* **Pilviympäristö (Deployment):** Render Cloud. Sama koodi toimii myös paikallisesti.



Jatkokehitys (Roadmap to full App)

Sovellus toimii tällä hetkellä toimivana MVP-versiona (Minimum Viable Product) pilvessä. Seuraavat kehitysaskeleet on jo suunniteltu:

1. **AI-agentti rajapintojen välille:** Tekoälypohjaisen integraatiokerroksen rakentaminen, joka lukee vapaamuotoisia muutospyyntöjä ja välittää validoidun datan automaattisesti kohdejärjestelmien API-rajapintoihin.

2. **Suojattu tunnistautuminen ja pääsynhallinta:** Käyttäjätunnistautumisen (esim. OAuth2 / JWT) lisääminen, jotta yrityskohtaiset muokkausoikeudet voidaan rajata roolipohjaisesti.

3. **Vahva tunnistautuminen ja pääsynhallinta** (Criipto / OAuth2 / OIDC): Arkkitehtuuri on suunniteltu integroitavaksi Criipton eID-tunnistautumiseen. Tunnistautuminen hyödyntää OAuth2/OIDC-protokollaa ja JWT-tokeneita, mikä mahdollistaa yrityskohtaisen roolipohjaisen pääsynhallinnan (RBAC) sekä kaupallisen B2B-käytön luotettavan audit trail -lokituksen.




**Lähdekoodi**

Sovelluksen varsinainen lähdekoodi on yksityisessä repositoriossa jatkokehityksen ja tietoturvan vuoksi.

-Vili
