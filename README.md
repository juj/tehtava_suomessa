<p align='center'>
  <img src="img/alkuteksti.png" alt="alkuteksti" width="300">
  <img src="img/bond_saab.png" alt="bond_saab" width="300">
</p>

# Tehtävä Suomessa, James Bond

Tämä repositorio sisältää John Gardnerin James Bond -kirjaan perustuvan Miikka Taurenin Commodore 64 -suomipelin ***Tehtävä Suomessa, James Bond*** arkistoituja tallenteita omilta C64-kaseteiltani.

<p align='center'>
  <img src="img/bond-etukansi.png" alt="bond-etukansi" width="300">
  <img src="img/bond-takakansi.png" alt="bond-takakansi" width="300">
</p>

Lue koko tarina [Skrolli 2026.4](https://skrolli.fi/) -lehteen kirjoitetusta jutusta.

## 1. `KASETTI 15`

<img src="img/miikka_tauren.png" alt="Miikka Tauren" width="300">

Pelin `KASETTI 15` -versio on Miikka Taurenin kehittämä pelin alkuperäinen versio.

- Pelaa [Tehtävä Suomessa, James Bond](https://juj.github.io/tehtava_suomessa/player.html?kasetti_15.prg) -pelin KASETTI 15 -versiota.
- Lataa [KASETTI 15.PRG](kasetti_15.prg). (Commodore 64 -ohjelma binäärimuodossa esim. VICE-emulaattoriin tai oikealle koneelle)
- Lataa [KASETTI 15.SEQ](kasetti_15.seq). (BASIC-listaus PETSCII-formaatissa)

Pelissä on kaksi kriittistä bugia, jotka aiheuttavat pelin sisäisen tilan sekoamisen. Spoilaamatta itse peliä, nämä bugit voi ohittaa seuraavasti:

- Aina kun syötät komennon `BENSIINIASEMA`lla, paina tämän jälkeen kerran `I`-näppäintä.
- Vältä syöttämästä komentoa `KATSO` kun tulet `TIENRISTEYS`-ruutuun. Komento vastaisi `TIELLA ON KYLTTI`.

## 2. `NAUHA 22`

<img src="img/jani_niskanen.png" alt="Jani Niskanen" width="300">

Pelin `NAUHA 22` -tallenne on Jani Niskasen tekemä muokkaus alkuperäisestä pelistä.

- Pelaa [Tehtävä Suomessa, James Bond](https://juj.github.io/tehtava_suomessa/player.html?nauha_22.prg) -pelin NAUHA 22 -tallennetta.
- Lataa [NAUHA 22.PRG](nauha_22.prg).
- Lataa [NAUHA 22.SEQ](nauha_22.seq).

## 3. Kasettilamerien ylläpitämä versio NT Rautasen Commodore 64-arkistosta

<img src="img/out_of_memory.png" alt="out_of_memory" width="300">

Aikanaan netissä palvelleen NT Rautasen Commodore 64 -arkiston sivulta löytyi toinen muokattu versio tästä pelistä. Arkisto löytyy nykyään [kasettilamerit.fi -sivulta](https://tietokonesivut.kasettilamerit.fi/commodore/archive/c64_tekstipelit.htm). Tämä versio pelistä ei ole alkuperäinen. Pelin muokkaaja on tuntematon ja tässä versiossa on itsepurkautuvasta pakkaajasta johtuva virhe, että peli kaatuu viimeistään lumiaurakohtaukseen.

- Pelaa [Tehtävä Suomessa, James Bond](https://juj.github.io/tehtava_suomessa/player.html?kasettilamerit.prg) -pelin kasettilamerit-tallennetta.
- Lataa [kasettilamerit.prg](kasettilamerit.prg).
- Lataa [kasettilamerit.seq](kasettilamerit.seq).

## 4. Pelin vuonna 2026 korjattu versio

Muokkasin pelistä version, joka sisältää korjauksia pelin alkuperäisiin bugeihin. Ehkä tätä voi pitää jonkinlaisena "2026 remastered lite" -versiona. Tämä versio ei ole sinänsä pakollinen, pelin voi pelata läpi alkuperäiseltä `KASETTI 15` -versiolta, kun välttää kahta edellämainittua kriittistä bugia.

- Pelaa [Tehtävä Suomessa, James Bond](https://juj.github.io/tehtava_suomessa/player.html?007suomessa.prg) -pelin vuonna 2026 bugikorjattua versiota.
- Lataa [007suomessa.prg](007suomessa.prg).
- Lataa [007suomessa.seq](007suomessa.seq).

Tässä versiossa on seuraavia muutoksia: (vahvoja pelispoilereita)

<details>
<summary>Näytä kaikki korjaukset</summary>

- Peli ei sekoa `BENSIINIASEMA`-ruudussa syötetyn komennon jälkeen.
- Peli ei sekoa `TIENRISTEYS`-ruudussa syötetyn `KATSO`-komennon jälkeen.
- Lumiaurat eivät ilmesty uudelleen kyseiseen ruutuun palatessa niistä selvitytymisen jälkeen, eikä `HEITA` -komento toista jo tuhottujen lumiaurojen räjäytystekstiä uudelleen.
- Lumiaurakohtauksen jälkeisessä ruudussa viholliset eivät ilmesty uudelleen jokaisella kerralla ruutuun matkustaessa.
- Patoruudusta ei pääse eteenpäin ennen kuin patoa virittävät pahikset on hoideltu. Tähän ruutuun on lisätty uusi teksti `"TIE ON VEDEN ALLA"`.
- Kranaatin heitto (`HEITA`) ei onnistu enää kun kranaatit ovat loppu.
- Lisätty rivinvaihto `"OSTA LIPPU ENSIN"`-tekstin perään tulostuksen yhtenäistämiseksi.
- Poistettu pelin sisäisiä muuttujia, joilla ei ole vaikutusta pelissä.
- Poistettu pelikoodista kommenttirivejä koodin pienentämiseksi.
- Muokattu ampumisäänitehosten toistossa käytettyä ilmeisesti väärää äänikanavarekisterin asetusta.

</details>
