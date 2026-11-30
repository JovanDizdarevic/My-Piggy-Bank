# Moj budžet: uputstvo za postavljanje (besplatno)

Treba ti oko pola sata, najlakše na računaru. Ne treba ti kartica ni Mac.

Šta dobijaš: aplikaciju na početnom ekranu iPhone-a, koja radi i bez interneta, a podaci su vezani za tvoj nalog.

## Šta je u paketu

| Datoteka | Čemu služi |
|---|---|
| `index.html`, `app.js` | sama aplikacija |
| `firebase-config.js` | **ovde upisuješ svoje Firebase podatke (korak 3)** |
| `manifest.webmanifest`, `sw.js` | home screen i rad bez interneta |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | ikonica sa kasicom |
| `startup-*.jpg` | roze ekran koji iPhone prikaže odmah pri pokretanju |
| `firestore.rules` | pravila baze (korak 2), ne ide u repozitorijum |

## Korak 1: Firebase projekat

1. Otvori https://console.firebase.google.com i prijavi se Google nalogom.
2. Dodirni **Create a project**, upiši ime (npr. `moj-budzet`). Google Analytics isključi.
3. Ne povezuj billing nalog i ne biraj plan Blaze. Ostaješ na besplatnom planu Spark.

## Korak 2: prijava, baza i pravila

1. U meniju levo: **Build, Authentication, Get started**. Uključi **Email/Password** (samo prvu opciju) i sačuvaj.
2. **Build, Firestore Database, Create database**. Izaberi lokaciju `eur3 (europe-west)` ili najbližu Evropi. Izaberi **Production mode**.
3. Otvori karticu **Rules**, obriši sve što piše i nalepi sadržaj datoteke `firestore.rules`. Dodirni **Publish**.

Ova pravila dozvoljavaju da svako čita i piše samo svoje podatke.

## Korak 3: podaci o aplikaciji

1. Na početnoj strani projekta dodirni ikonicu **`</>`** (Web).
2. Upiši ime (npr. `budzet`). **Firebase Hosting ne uključuj.** Dodirni **Register app**.
3. Prikazaće se `firebaseConfig` sa šest vrednosti. Otvori `firebase-config.js` (običnim uređivačem teksta) i svaku `"UPISI-OVDE"` zameni odgovarajućom vrednošću. Dobija se nešto ovako:

```js
window.FIREBASE_CONFIG = {
  apiKey: "AIza....",
  authDomain: "moj-budzet.firebaseapp.com",
  projectId: "moj-budzet",
  storageBucket: "moj-budzet.firebasestorage.app",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

Ove vrednosti nisu tajne, zaštitu daju prijava i pravila iz koraka 2.

## Korak 4: GitHub Pages

1. Napravi besplatan nalog na https://github.com.
2. Gore desno **+, New repository**. Ime `budzet`, izaberi **Public**, dodirni **Create repository**.
3. Dodirni **uploading an existing file**, prevuci u prozor **sve datoteke iz foldera `site`** (osim `firestore.rules`, koji nije u njemu) i dodirni **Commit changes**.
4. **Settings, Pages**. Pod "Build and deployment" izaberi **Deploy from a branch**, granu **main**, folder **/ (root)**, pa **Save**.
5. Posle jednog do dva minuta na vrhu te strane pojavi se adresa, oblika `https://TVOJE-IME.github.io/budzet/`.

Kod je javan, ali tvoji podaci nisu, jer su iza prijave.

## Korak 5: Firebase mora da zna tvoju adresu

Bez ovoga prijava neće raditi.

1. U Firebase-u: **Authentication, Settings, Authorized domains, Add domain**.
2. Upiši `TVOJE-IME.github.io` (bez `https://` i bez `/budzet`).

## Korak 6: iPhone

1. Otvori adresu iz koraka 4 u **Safari-ju**.
2. **Napravi nalog** (e-mail i lozinka, bar 6 znakova). Za prvu prijavu treba internet.
3. Dugme za deljenje (kvadrat sa strelicom), pa **Add to Home Screen**, pa **Add**.
4. Otvori aplikaciju sa ikonice. Prijava ostaje.

Pri pokretanju se prikaže roze ekran sa kasicom (oko sekund i po), pa se otvori aplikacija. Dodirom na njega ga preskačeš. Ako posle dodavanja na početni ekran vidiš beo ekran pri pokretanju, obriši ikonicu i dodaj je ponovo, jer iPhone ponekad zadrži staru sliku za pokretanje.

Preporuka: prvo je isprobaj u Safari-ju, pa tek onda dodaj na početni ekran. **Prijavi se i unesi nešto i iz aplikacije na početnom ekranu**, jer Apple čuva podatke Safari-ja i aplikacije sa ikonice odvojeno.

## Rad bez interneta

- Otvaranje i unosi rade bez interneta. Dok nema veze, gore se vidi "Bez interneta", a unosi se čuvaju na telefonu.
- Kad se internet vrati, sve se samo sinhronizuje.
- Prvo otvaranje i prijava traže internet. Posle toga radi i bez njega.

## Ako nešto ne radi

| Problem | Šta da uradiš |
|---|---|
| Piše "Još nije podešeno" | `firebase-config.js` nije popunjen ili nije ubačen na GitHub |
| "Prijava e-mailom nije uključena" | korak 2.1 |
| Prijava ne uspeva, a podaci su tačni | korak 5 (dodaj domenu) |
| "Pravila baze nisu podešena" | korak 2.3, proveri da si dodirnuo Publish |
| Posle izmene datoteka vidiš staru verziju | u `sw.js` promeni `budzet-v2` u `budzet-v3` i ponovo ubaci datoteku |
| Zaboravljena lozinka | na ekranu za prijavu dodirni "Zaboravljena lozinka" |

## Gde su podaci i koliko košta

- Podaci su u Firebase-u (Firestore), pod tvojim nalogom. Svaki mesec je jedan dokument.
- Besplatan plan ima dnevnu kvotu: 20.000 upisa i 50.000 čitanja ([izvor](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans)). Za lični budžet je to višestruko više nego što trošiš. Ako se kvota ikad potroši, aplikacija stane do kraja meseca, ali ništa se ne naplaćuje dok ne uključiš plaćeni plan.
- GitHub Pages je besplatan za javne repozitorijume ([izvor](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)).

## Šta je u aplikaciji

- **Unos:** kasica sa jednim dodirom (5.000 din, menja se), kategorije, poslednji unosi, poništavanje.
- **Mesec** i **Godina:** pregled kao u prvoj verziji, sa prelaskom između meseci i godina.
- **Statistika:** potrošnja do sada, dnevni prosek i procena do kraja meseca, limit i koliko možeš da trošiš dnevno, poređenje sa prošlim mesecom po kategorijama, tempo štednje i kad stižeš do cilja, grafikon 12 meseci, proseci i najveći troškovi.
- **Podešavanja (zupčanik):** mesečni limit, cilj za kasicu, kategorije, odjava.

Izvoz u Excel nije u ovoj verziji.
