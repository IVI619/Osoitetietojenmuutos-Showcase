# Osoitetietojenmuutos-Showcase

Yritystietojen hallinta- ja päivitysalusta

Pilvipohjainen web-sovellus suomeksi ja englanniksi, joka tehostaa ja automatisoi yritysten perustietojen muutosten hallintaa. Sovellus on rakennettu kevyellä ja riippumattomalla arkkitehtuurilla hyödyntäen puhtaasti Pythonin omia vakiokirjastoja.

Ohjelma kokoaa tarkistuslistan ja kopioitavan tekstin yrityksen osoitteenmuutosta varten. Käyttäjä vie ilmoituksen itse vastaanottajan palveluun.

Yrityshaku lukee PRH:n avointa YTJ-dataa palvelimen kautta osoitteesta, joka on vakiona YTJ_API. Haku ei päivitä rekisteriä.

Suunnitelman linkit ovat kolmen tahon ohjesivuja. Ne on määritelty vakiossa LINKS. Yksi klikkaus avaa yhden välilehden. Pankki, vakuutus ja kumppanit eivät saa linkkiä, eikä heille lähde viestiä.


**Live-demo:** Avaa sovellus Renderissä [https://yritystenosoitteenvaihtopohja.onrender.com]
*Huom: Sovellus pyörii Renderin ilmaistilassa, joten ensimmäinen lataus voi kestää noin 10-30 sekuntia palvelimen herätessä lepotilasta.

Ratkaistu ongelma ja käyttötarkoitus:

Yritysten tietojen (esim. yhteystiedot, osoitteet, statusmuutokset) päivittäminen eri järjestelmiin on usein manuaalista ja virhealtista. Tämä alusta tarjoaa keskitetyn käyttöliittymän ja käsittelylogiikan tietojen syöttämiseen, validointiin ja muuntamiseen eri tiedostomuotojen (CSV/JSON) välillä.

Tekninen toteutus (Zero-Dependency Architecture):

Sovellus on toteutettu tietoisesti **ilman ulkoisia sovelluskehyksiä tai kirjastoja** (zero third-party dependencies). Tämä takaa maksimaalisen suorituskyvyn, helpon ylläpidettävyyden sekä syvällisen hallinnan HTTP-pyyntöjen ja tietoturvan (kuten syötteiden suodatuksen) osalta.


* **Backend & Palvelin:** Python (`http.server`, `urllib`) – Räätälöity HTTP-palvelin ja reititys.
* **Liiketoimintalogiikka:** Modulaarinen rakenne (`logic.py`), joka erottaa käyttöliittymän ja tiedonkäsittelyn toisistaan.
* **Tiedonkäsittely ja validointi:** `json`, `csv`, `re` (säännölliset lausekkeet datan tarkistukseen), `io`, `pathlib`.
* **Tietoturva & UI-renderöinti:** `html` (XSS-haavoittuvuuksien estäminen syötteitä käsiteltäessä).
* **Pilviympäristö (Deployment):** Render Cloud.





Jatkokehitys (Roadmap to full App)

Sovellus toimii tällä hetkellä toimivana MVP-versiona (Minimum Viable Product) pilvessä. Seuraavat kehitysaskeleet on jo suunniteltu:

1. **AI-agentti rajapintojen välille:** Tekoälypohjaisen integraatiokerroksen rakentaminen, joka lukee vapaamuotoisia muutospyyntöjä ja välittää validoidun datan automaattisesti kohdejärjestelmien API-rajapintoihin.

2. **Suojattu tunnistautuminen ja pääsynhallinta:** Käyttäjätunnistautumisen (esim. OAuth2 / JWT) lisääminen, jotta yrityskohtaiset muokkausoikeudet voidaan rajata roolipohjaisesti.

3. **Vahva tunnistautuminen ja pääsynhallinta** (Criipto / OAuth2 / OIDC): Arkkitehtuuri on suunniteltu integroitavaksi Criipton eID-tunnistautumiseen. Tunnistautuminen hyödyntää OAuth2/OIDC-protokollaa ja JWT-tokeneita, mikä mahdollistaa yrityskohtaisen roolipohjaisen pääsynhallinnan (RBAC) sekä kaupallisen B2B-käytön luotettavan audit trail -lokituksen.




**Lähdekoodi**

Sovelluksen varsinainen lähdekoodi on yksityisessä repositoriossa jatkokehityksen ja tietoturvan vuoksi.

-Vili
