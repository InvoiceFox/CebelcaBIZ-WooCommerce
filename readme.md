# Čebelca BIZ dodatek za WooCommerce

Brezplačen, odprtokoden WordPress vtičnik, ki poveže WooCommerce s storitvijo Čebelca BIZ: samodejno ustvarja kupce, račune in predračune, beleži plačila, po potrebi davčno potrjuje račune in odpisuje zalogo — vse glede na status naročila.

## Zahteve

- WordPress 5.4 ali novejši
- PHP 7.2 ali novejši
- WooCommerce 3.9 ali novejši (testirano do 11.3.1)
- Podpora za HPOS (High-Performance Order Storage) in blokovno košarico

**Trenutna verzija: 0.10.0**

## Namestitev

1. Prenesite ZIP iz [GitHub repozitorija](https://github.com/InvoiceFox/CebelcaBIZ-WooCommerce).
2. V WordPressu pojdite na **Vtičniki > Dodaj novega > Naloži vtičnik**.
3. Naložite in aktivirajte vtičnik.
4. Nastavitve najdete v **WooCommerce > Nastavitve > Integracije > Čebelca BIZ**.

## Osnovne nastavitve

1. V **Čebelca BIZ > Nastavitve > Dostop** aktivirajte API in kopirajte ključ.
2. Ključ vnesite v polje **Skrivni API ključ**.
3. **Možne davčne stopnje** — vnesite vse stopnje DDV, ločene z vejico (npr. `0, 5, 9.5, 22`).
4. **Pretvorba načinov plačila** — preslikajte WooCommerce plačilne načine v Čebelca BIZ.

### Pretvorba načinov plačila

Format:

```
woocommerce_id->cebelca_nacin;drugi_id->drugi_nacin
```

Primer:

```
stripe->Kartica;paypal->PayPal;bacs->Bančno nakazilo;cod->Po povzetju
```

Uporabite lahko **ID** ali **naziv** plačilnega načina. Priporočamo ID-je, ker so stabilni ne glede na jezik ali nastavitve. V nastavitvah je na voljo pomočnik, ki prikaže nameščene plačilne načine, njihove ID-je in načine plačila iz zadnjih naročil.

Če mapiranje manjka, vtičnik prikaže opozorilo in plačila v Čebelci ne zabeleži.

## Akcije ob spremembi statusa

Za vsak status naročila (Zadržano, V obdelavi, Zaključeno) izberete akcijo:

- **Brez akcije**
- **Ustvari predračun**
- **Ustvari predračun, pošlji PDF po e-pošti**
- **Ustvari osnutek računa**
- **Ustvari in izdaj račun** (z možnostmi za označitev plačila, odpis zaloge in pošiljanje PDF-ja)

Račun naj se kreira le ob enem statusu, sicer pride do podvajanja. Za začetek priporočamo **Ustvari osnutek računa** pri statusu **Zaključeno**.

## Preprečevanje podvojenih računov

Z nastavitvijo **Prepreči podvojene račune iz enega naročila** preprečite, da bi se za isto naročilo ustvarilo več dokumentov iste vrste (npr. ob večkratni spremembi statusa naprej in nazaj).

- **Vklopljeno:** vtičnik strežniku Čebelca pošlje `prevent_duplicates=1`. Če dokument za to naročilo (`id_document_ext`) že obstaja, strežnik ustvarjanje zavrne; vtičnik prikaže obvestilo in doda opombo k naročilu.
- **Izklopljeno (privzeto):** vedenje ostane nespremenjeno, podvojeni dokumenti so dovoljeni.

## Davčna blagajna (fiskalizacija)

Za avtomatsko davčno potrjevanje:

1. Označite **Aktiviraj davčno potrjevanje**.
2. **Načini plačila kjer dav. potrdi** — z vejico ločite načine, ki naj se potrjujejo; `*` pomeni vse.
3. Vnesite **ID prostora in blagajne**, **Osebno davčno številko** in **Osebni naziv izdajatelja**.

Pred vklopom preverite, da se računi (zlasti davki in poštnina) kreirajo pravilno. Račune lahko davčno potrjujete tudi ročno v sami Čebelci.

## Zaloga

Za avtomatski odpis zaloge vnesite **ID Skladišča** in poskrbite, da so SKU kode v WooCommerce enake šifram artiklov v Čebelca BIZ. Če želite, da se SKU izpiše tudi na računu, označite **Naj se postavkam doda SKU**.

## Beleženje dogodkov (debug)

Vklopite **Aktiviraj beleženje dogodkov**. Dnevnik se shranjuje v zaščiteni mapi pod `wp-content/uploads/cebelcabiz-logs/` in ga lahko pregledate, počistite ali prenesete na dnu nastavitvene strani.

## Odpravljanje težav

- **"Način plačila manjka v nastavitvah pretvorbe"** — vklopite beleženje, naredite testno naročilo in v dnevniku poiščite dejanski ID plačilnega načina, nato ga dodajte v mapiranje.
- **Račun se ne izda** — preverite, ali je izračunana davčna stopnja na seznamu **Možne davčne stopnje**.
- **PDF ni pripet e-pošti** — preverite povezavo s strežnikom Čebelca BIZ in morebitne varnostne filtre (npr. Imunify360/ModSecurity).

## Dnevnik sprememb

- **0.10.0** — podpora za HPOS in blokovno košarico, preprečevanje podvojenih računov (`prevent_duplicates`), združljivost s PHP 8.5, izboljšana varnost (brez zapisovanja API ključa in osebnih podatkov v dnevnik), številni popravki.
- **0.9.x** — izboljšano mapiranje plačilnih načinov, izbira jezika računa, validacija PDF datotek, dnevnik dogodkov.

## Avtor

Janko Metelko za Refaktor d.o.o.
