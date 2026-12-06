# YOLISTA → Εφαρμογή στα Stores με PWABuilder

**Live PWA:** https://xomagr-eng.github.io/yolista/
Το PWABuilder «τυλίγει» το υπάρχον PWA σε πακέτα **Android (Google Play)** και **Windows (Microsoft Store)** — χωρίς καθόλου ξαναγράψιμο κώδικα.

> Για **iOS/App Store** το PWABuilder δεν φτιάχνει πακέτο· χρειάζεται **Capacitor + Mac + Apple Developer (99$/έτος)**. (ξεχωριστή διαδικασία — δες τέλος)

---

## Προαπαιτούμενα (μία φορά)
- ✅ Το PWA είναι ήδη live σε **https** με manifest + service worker + icons (έτοιμο).
- 💳 **Google Play Developer account** — εφάπαξ **25$** (play.google.com/console).
- 💳 (προαιρετικά) **Microsoft Partner account** για το Windows Store — εφάπαξ ~19$ (ή συχνά δωρεάν για ατομικούς).
- 📄 Μια **Πολιτική Απορρήτου** σε δημόσιο URL (το ζητά το Google Play). Μπορούμε να φτιάξουμε μία σελίδα `privacy.html` στο repo.

---

## ΒΗΜΑ 1 — Έλεγχος στο PWABuilder
1. Άνοιξε **https://www.pwabuilder.com**
2. Κόλλησε το URL: **https://xomagr-eng.github.io/yolista/** → **Start**.
3. Θα δεις «βαθμολογία»: **Manifest ✓, Service Worker ✓, Security (https) ✓**.
   - Αν βγάλει μικρο-προειδοποιήσεις (π.χ. `screenshots`, `categories`), είναι προαιρετικές — τις προσθέτουμε στο manifest αν θες πιο «γεμάτη» καρτέλα store.

## ΒΗΜΑ 2 — Πακέτο Android (Google Play)
1. Πάτησε **Package for stores → Android → Google Play**.
2. Συμπλήρωσε:
   - **Package ID (ΜΟΝΙΜΟ, δεν αλλάζει ποτέ):** π.χ. `io.github.xomagr_eng.yolista`
   - **App name:** YOLISTA
   - **App version:** 1.0.0 / **Version code:** 1
   - **Signing key:** άφησε **«Create new»** → το PWABuilder φτιάχνει κλειδί.
3. **Download** → παίρνεις ένα `.zip` που περιέχει:
   - `app-release-signed.aab` ← αυτό ανεβαίνει στο Google Play
   - `signing.keystore` + `signing-key-info.txt` (κωδικοί)
   - `assetlinks.json`
4. **⚠️ ΚΡΙΣΙΜΟ: φύλαξε το `signing.keystore` + τους κωδικούς σε ασφαλές μέρος.** Χωρίς αυτό δεν μπορείς ποτέ να ανεβάσεις update της ίδιας εφαρμογής.

## ΒΗΜΑ 3 — Digital Asset Links (για να ανοίγει χωρίς μπάρα διεύθυνσης)
Η εφαρμογή Android (TWA) πρέπει να «επαληθεύσει» ότι ανήκει στο site.
- Το αρχείο `assetlinks.json` πρέπει να σερβίρεται στη **ρίζα του domain**:
  `https://xomagr-eng.github.io/.well-known/assetlinks.json`
- Αφού το domain είναι το `xomagr-eng.github.io` (repo της Εργαλειοθήκης), το κρυφό αρχείο `.well-known/assetlinks.json` μπαίνει **εκεί** (δεν φαίνεται πουθενά — δεν «λιστάρει» το YOLISTA στην πύλη).
- Περιέχει το **SHA-256 fingerprint** του signing key (το δίνει το PWABuilder/το zip).
  👉 Πες μου «βάλε το assetlinks» και το προσθέτω εγώ με ένα push.

## ΒΗΜΑ 4 — Ανέβασμα στο Google Play Console
1. **Create app** → όνομα YOLISTA, γλώσσα Ελληνικά, «App», «Free».
2. **Production → Create release** → ανέβασε το `app-release-signed.aab`.
3. Συμπλήρωσε την καρτέλα:
   - Σύντομη & πλήρης περιγραφή, **icon 512×512** (`assets/icon-512.png`), **feature graphic 1024×500**, τουλάχιστον **2 screenshots** κινητού.
   - **Privacy Policy URL** (υποχρεωτικό).
   - **Content rating** (ερωτηματολόγιο), **Data safety** (τι δεδομένα — εδώ: όλα τοπικά στη συσκευή).
4. **Send for review** → εγκρίνεται συνήθως σε λίγες ώρες–μέρες.

## ΒΗΜΑ 5 — (προαιρετικά) Windows Store
- Στο PWABuilder: **Package → Windows** → κατεβάζεις `.msixbundle` → ανεβαίνει στο Microsoft Partner Center.

---

## iOS / App Store (ξεχωριστά)
Χρειάζεται **Mac**:
1. `npm create @capacitor/app` ή πρόσθεσε Capacitor σε wrapper, βάλε το URL ως webview / ή πακετάρισε τα αρχεία.
2. `npx cap add ios` → άνοιγμα σε **Xcode** → υπογραφή με **Apple Developer (99$/έτος)** → ανέβασμα στο **App Store Connect**.
> (Εναλλακτικά, στο iPhone δουλεύει ήδη ως PWA: Safari → «Προσθήκη στην οθόνη Αφετηρίας».)

---

## Τι μπορώ να κάνω ΕΓΩ για σένα (πες μου ποιο)
- ✅ Να προσθέσω `screenshots` + `categories` + `shortcuts` στο **manifest** (πιο πλήρης καρτέλα store).
- ✅ Να φτιάξω σελίδα **`privacy.html`** (Πολιτική Απορρήτου) και να την ανεβάσω.
- ✅ Να βάλω το **`.well-known/assetlinks.json`** (μόλις μου δώσεις το SHA-256 από το PWABuilder).
- ✅ Να ετοιμάσω **feature graphic / screenshots** κατευθυντήριες.

*Τα βήματα με λογαριασμό, πληρωμή και κωδικούς τα κάνεις εσύ — δεν βάζω εγώ κωδικούς/πληρωμές.*
