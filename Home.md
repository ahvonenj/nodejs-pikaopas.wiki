![](http://dab1nmslvvntp.cloudfront.net/wp-content/uploads/2015/07/1436439824nodejs-logo.png)

Mikäli tuota Node.js tulee käytettyä, niin keräillään tänne siihen liittyviä asioita.

## Node.js (ja NPM) asennus

Noden asennus Windowsille on lähinnä yhden .msi installerin ajaminen. Linuxille noden saa helposti apt-getillä, mikäli distro sattuu apt-gettiä tukemaan. Mikäli distro ei tue apt-gettiä, niin asennus on hieman monimutkaisempi, mutta [näillä ohjeilla](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-a-centos-7-server) se onnistuu esimerkiksi CentOS:lle. NPM tulee yleisesti samassa paketissa kuin itse Node, joten sen asennusta ei tarvitse sen kummemmin miettiä.

## Node.js

### Sivusto

https://nodejs.org/en/

## Mikä se on

JavaScript-runtime ympäristö. Eli keino ajaa (tehokkaasti) JavaScriptillä kirjoitettua koodia paikallisesti tietokoneella tai palvelimella, ilman selainta. Eli siis se mahdollistaa vaikka tavallisten työpöytäsovelluksien kirjoittamisen JavaScriptillä.

### Mitä sillä tehdään

Nodea käytetään usein webbiserverinä, mutta tosiasiassa Node itsessään ei ole mikään serverisovellus, joskin Noden arkkitehtuuri mahdollistaa (tapahtumapohjaisen) webbiserverin tekemisen. Yleensä jos Nodella pyöritetään webbiserveriä, niin siihen käytetään valmista [Express](http://expressjs.com/) nimistä pakettia, mikä löytyy NPM:stä.

## Node Package Manager (NPM)

### Sivusto

https://www.npmjs.com/

### Mikä se on

Package manager Node.js:ää varten. Verrattavissa esimerkiksi aptitudeen (apt-get), yumiin tai vaikka [nugettiin](https://www.nuget.org/), eli mm. Visual Studion paketinhallintasovellukseen.

### Mitä sillä tehdään

Sieltä etsitään hyödyllisiä, pieniä sekä isoja kirjastoja Node.js:ää varten. Esimerkiksi [minimist](https://www.npmjs.com/package/minimist) on näppärä apuväline Node.js-ohjelmalle annettujen argumenttien parseemista varten. Näitä paketteja löytyy vaikka mihin tarpeeseen.

## Miten Nodea käytetään

Jos oletetaan, että Node on asennettu palvelimelle tai koneelle, niin Noden käyttö on varsin helppoa.

- Ensin tehdään johonkin kansio sillä nimellä miksi haluaa Node-ohjelmaansa kutsua, vaikka helloworld
- Sitten tähän juuri luotuun kansioon pitää suunnistaa command linellä (jos siis windows, linuxissa nyt ei hirveästi vaihtoehtoja muutenkaan ole)
- Komentorivillä ajetaan kansion sisässä komento `npm init`, joka sitten kysyy sinulta projektiin liittyviä tietoja, kuten esimerkiksi projektin nimeä, versiota, tekijää, ... Nämä voi hakata enterillä pois tai kirjoittaa tarkaa jos niin haluaa
- Nyt tähän kansioon on ilmestynyt `package.json` niminen tiedosto, mikä pitää sisällää projektiin liittyviä (meta)tietoja, joista tarkein tieto on NPM-paketit, joista projektisi on riippuvainen.
- Mikäli kansiossa ei vielä ole `index.js` nimistä tiedostoa, niin tässä vaiheessa kannattaa luoda se. Tämä on ikäänkuin Node-projektisi "main.c" tai vastaava.
- Tässä vaiheessa tuonne index.js:ään voi nyt sitten koodailla mitä haluaa, esimerkiksi vaikka `console.log('hello world')`
- Juuri tekemäsi ohjelman saa käyntiin ajamalla komennon `node index.js` kansiossa. Mikäli kirjoitit `index.js`:ään edellisen kohdan console.login, niin komentorivilläsi tulisi nyt lukea hello world.

### NPM pakettien käyttö

Jos nyt halutaan käyttää vaikka jo aiemmin mainittua [minimist](https://www.npmjs.com/package/minimist) nimistä argumenttiparseroijaa, niin se onnistuu kolmessa osassa.

Ensin mennään [minimistin NPM-sivulle](https://www.npmjs.com/package/minimist) ja luetaan mikä komento oikeassa yläkulmassa lukee (`npm install minimist`). Tämä komento on tarkoitus ajaa projektikansion sisällä myöskin, mutta ei ihan tuollaisenaan, vaan `npm install minimist -s` jolloin kytkin `-s` tarkoittaa, että haluat tehdä projektisi riippuvaiseksi tästä paketista, jolloin se kirjoitetaan automaattisesti `package.json`:iin. Tämän `-s` kytkimen käyttö on suotavaa, koska muuten ohjelmasi käyttäjä ei saa helposti asennettua paketteja, joista ohjelmasi on riippuvainen.

On myös mahdollista käyttää kytkintä `-g`, mutta tämä ei ole suotavaa. `-g` tarkoittaa, että haluat asentaa kyseisen paketin globaalisti koko järjestelmään, eli että se on automaattisesti mukana jokaisessa projektissa. `-g` kytkintä kannattaa siis käyttää vain jos asennat joitain hyvin yleisiä, kuten esimerkiksi joitain utilityfunktio-paketteja.

Nyt siis paketti on haettu NPM repositoriosta, asennettu projektiin ja merkitty projektin riippuvaisuudeksi. Projektikansioon on ilmestynyt `node_modules` kansio, mikä sisältää asentamasi pakettien koodit. Seuraavaksi se pitää importtaa kooditiedostoon, eli tässä tapauksessa ainoaan tiedostoon, eli `index.js`:ään mukaan. Tämä on täysin vastaavaa kuin importtaisi C++:ssa tai C#:ssa jotain.

Importtaus tälle paketille tapahtuu kirjoittamalla `index.js` tiedoston alkuun `var argv = require('minimist')(process.argv.slice(2));`. Tämänkin rivin löytää aina paketin NPM-sivulta.

Nyt kun paketti on asennettu ja importattu kooditiedostoon, niin sitä voi käyttää. Tämän paketti toimii niin, että sama rivi millä paketti importataan tekeekin jo kaiken oleellisen ja muuttuja `argv` sisältää siis nyt käyttäjän antamat argumentit, kun käyttäjä on käynnistänyt ohjelman.

### Natiivit paketit

Node pitää sisällään myös [natiiveja paketteja](https://nodejs.org/dist/latest-v5.x/docs/api/), ihan niinkuin vaikka C#:ssa on System, mistä voi suoraan importtaa tavaraa hakematta niitä mistään paketinhallinnasta.

Yksi natiivi paketti on esimerkiksi [File System](https://nodejs.org/dist/latest-v5.x/docs/api/fs.html), jonka avulla node-ohjelma pääsee helposti käsiksi isäntäjärjestelmän tiedostoihin.

Jotta File System paketin metodeja voidaan käyttää, niin täytyy filesystem ensinki importtaa kooditiedostoon. Tämä tapahtuu tutulla tavalla kirjoittamalla `var fs = require('fs')` kooditiedoston alkuun.

Nyt siis muuttuja fs pitää sisällään koko File System paketin toiminnot ja voidaan esimerkiks käyttää seuraavaa koodinpätkää `fs.renameSync(oldPath, newPath)` mikä siis nimeää tiedoston uudelleen, kunhan sille antaa polun vanhaan tiedostoon ja polun uuteen tiedostoon, eli esimerkiksi : `fs.renameSync('asd.txt', 'qwerty.txt')`. Olettaen, että samassa kansiossa missä `index.js` sijaitsee on olemassa tiedosto nimelta `asd.txt`.

### Synkroniset ja asynkroniset metodit

Edellisessä kohdassa käytettiin yksinkertaisuuden vuoksi **synkronista** uudelleennimeämismetodia. Tämä ei ole kuitenkaan suotavaa, sillä se tekee Node-ohjelmista tökkiviä, hitaita ja virhekäsittelemättömiä. Vastauksena ongelmaan on **asynkronisten** metodien käyttö.

Asynkroniset metodit toimivat pohjimmiltaan samalla tavalla kuin synkroniset, mutta asynkronisille metodeille määritellään muiden argumenttien lisäksi callback-argumentti, eli funktio joka ajetaan kun varsinainen metodi on ajettu.

Täällä callback-funktion sisässä tapahtuu sitten virheenkäsittely ja jatkotoimenpiteet. Esimerkki:

```
var fs = require('fs');

var myFile = '/tmp/test';  
fs.readFile(myFile, 'utf8', function(err, txt) {  
    if (err) return console.log(err);

    txt = txt + '\nAppended something!';
    fs.writeFile(myFile, txt, function(err) {
        if(err) return console.log(err);
        console.log('Appended text!');
    });
});
```

Asynkronisia metodeja käyttäessä tulee muistaa, että ne ovat siis kuin ajax-kutsuja, eli niistä tietää vasta silloin että ne on ajettu, kun metodi kutsuu sille määritettyä callbackkiaan. Nodessa tulee kuitenkin helposti vastaan tilanteita, joissa asiat pitää kuitenkin tehdä tietyssä järjestyksessä, jolloin helposti nämä asynkroniset metodikutsut ja callbackit muodostavan callbackin callbackin callbackkejä ja suuren määrän sisentelyä. Tähänkin on olemassa lääke / lääkkeitä, joista kerrotaan täällä: http://stackabuse.com/avoiding-callback-hell-in-node-js/

### Jonkun muun tekemän Node-ohjelman "asentaminen" ja ajaminen

Olet siis saanut joltakulta kansion, joka sisältää mahdollisesti perus Node-ohjelman, eli kansiossa on ainakin tiedostot `index.js` ja `package.json` sekä mahdollisesti kansio `node_modules`. Ensimmäiseksi sinun täytyy taas suunnistaa komentorivillä kyseiseen projektikansioon.

Muiden tekemät Node-ohjelmat "asennetaan" ajamalla yksinkertaisesti komento ´npm install` ohjelman kansiossa. Mikäli ohjelman package.json on järkevä, niin tämän komennon tulisi asentaa lokaalisti tälle projektille kaikki sen tarvitsemat riippuvaisuudet.

Nyt ku ohjelma on "asennettu", niin sen voi ajaa tutulla komennolla `node index.js`.