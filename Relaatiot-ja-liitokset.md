# Relaatiot

Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relaatiotermiä kuitenkin käytetään silloin kun puhutaan, miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avulla. Pyrkimyksenä on estää virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla voidaan myös rajoittaa tietojen päivittämistä ja poistamista tietokannasta.

Taulujen välisiä relaatioita on esim. seuraavat:

* Yksi-yhteen -> turha, taulut voidaan yhdistää yhdeksi tauluksi
* Yksi-moneen -> tavoite
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi

![kuva](https://github.com/daekkis/SQLServerAsennus/assets/156065221/0b710284-1230-4339-aaad-c0ad6f526d67)

Ylläolevassa kuvassa on yksi-moneen-relaatio `Työntekijä`-taulun ja `Liittymä`-taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijällä on nolla, yksi tai montaa liittymää. Kuvassa on standardoitu esitystapa. Useimmat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa: 

![kuva](https://github.com/daekkis/SQLServerAsennus/assets/156065221/02b4bab6-3c17-41a8-b948-015b0931cf66)

Avain kuvaa yhtä ja äärettömän merkki monta.

## Yksi-yhteen relaatio

Seuraavassa esimerkissä yhdellä työntekijälle on yksi työnimike. Relaatio on sallittu, mutta turha, sillä taulut voidaan yhdistää.

![kuva](https://github.com/daekkis/SQLServerAsennus/assets/156065221/1aba4b87-b9f8-48fd-b8bf-a127d00a7fc6)

Yhdistämisen jälkeen tilanne on tämä:

![kuva](https://github.com/daekkis/SQLServerAsennus/assets/156065221/db467a39-8196-4b1d-ae9f-aa74307b6640)

## Monta-moneen-relaatio

Monta-moneen relaatiot ovat mahdollisia ja jopa sallittuja monissa SQL-toteutuksissa. Hyvä tapa on kuitenkin hankkiutua niistä eroon purkamalla relaatio kahdeksi yksi-moneen relaatioksi. Esimerkissä työntekijällä voi olla monta puhelinta, mutta yhtä puhelinta ei voi käyttää useampi henkilö:

image

Kuvassa on määritelty monta-moneen liitos. Todellisuudessa samaa puhelinnumeroa ei voi kirjoittaa Liittymä-tauluun toistamiseen, koska se on olta taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:sta. Yleisin ratkaisu on kuitenkin tehdä uusi taulu Puhelimen käyttäjä, joka käyttää viiteavaimina sekä Puhelinnumeroa että TyöntekijäID:tä.

image
Pages 2

[Home](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/wiki)

    [Relaatiot ja liitokset](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/wiki/Relaatiot-ja-liitokset)
        [Relaatiot](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/wiki/Relaatiot-ja-liitokset#relaatiot)
        [Yksi-yhteen relaatio](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/wiki/Relaatiot-ja-liitokset#yksi-yhteen-relaatio)
        [Monta-moneen-relaatio](https://github.com/Raision-seudun-koulutuskuntayhtyma/SQLServerAsennus/wiki/Relaatiot-ja-liitokset#monta-moneen-relaatio)

Clone this wiki locally