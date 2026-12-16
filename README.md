# Gabarit entre poteaux · Building envelope between poles · מעטפת בניין בין עמודים

**Français** · [English](#english) · [עברית](#עברית)

![Démonstration : bâtiment en 3D à Netivot, la partie rouge dépasse la hauteur autorisée](images/demo.gif)

> Application 3D pour vérifier en quelques secondes si un projet d'immeuble respecte la hauteur maximale autorisée, directement sur le terrain réel, dans toutes les villes d'Israël.

📩 **Démo, licence ou étude sur mesure : [sud.israel@yahoo.fr](mailto:sud.israel@yahoo.fr)**

---

## Français

### Ce que fait l'application

1. Vous choisissez la ville (179 villes et conseils locaux, de Eilat à Kiryat Shmona) ou tapez une adresse.
2. Vous placez deux poteaux **A** et **B** sur la façade, sur la vraie vue satellite, ou en tapant leurs coordonnées exactes (ITM, GPS ou UTM).
3. Vous indiquez la profondeur, le nombre de niveaux et la hauteur d'étage.
4. Vous saisissez la hauteur maximale autorisée, lue dans la תב״ע de la parcelle.
5. L'immeuble apparaît en 3D à sa place, et le verdict tombe : **Conforme** (avec la marge restante) ou **Dépasse la limite** (avec le nombre de niveaux à retirer). La partie en trop est affichée en rouge.

### Pour qui

- **Investisseurs** : estimer vite le potentiel d'un terrain (emprise, plancher brut, volume, niveaux possibles) avant d'aller plus loin.
- **Agents immobiliers** : montrer à un client, en 3D et sur le vrai quartier, ce qui peut être construit.
- **Particuliers** : comprendre un projet de surélévation ou de construction avant de consulter un architecte.

### Fonctionnalités

- Vue 3D et vue en plan sur imagerie satellite haute résolution.
- Toutes les villes d'Israël, recherche d'adresse limitée à la ville choisie.
- Coordonnées précises des poteaux en ITM (רשת ישראל החדשה), GPS ou UTM 36N, avec réglage fin au clavier (10 cm).
- Calculs instantanés : distance, emprise au sol, hauteur, niveaux max, plancher brut, volume.
- Bâtiments voisins visibles, transparents ou masqués.
- Bouton « Ouvrir dans GovMap » pour vérifier le cadastre et le zonage au même endroit.
- Interface et tutoriel en **français, anglais et hébreu** (hébreu de droite à gauche).
- Un seul fichier, protégé par mot de passe, qui s'ouvre dans le navigateur sans installation.

### Captures d'écran

| Vue 3D : dépasse la limite | Vue en plan : conforme |
|---|---|
| ![Vue 3D, dépasse la limite](images/01-3d-depasse.jpg) | ![Vue en plan, conforme](images/02-plan-conforme.jpg) |
| **Interface en hébreu** | **Tutoriel intégré (anglais)** |
| ![Interface en hébreu](images/03-hebreu.jpg) | ![Tutoriel en anglais](images/04-aide-anglais.jpg) |

### Limites

- C'est un outil d'**étude préliminaire**. Il ne remplace ni un permis de construire, ni l'avis d'un architecte, d'un géomètre ou de la mairie.
- La hauteur maximale est saisie par l'utilisateur à partir de la תב״ע : l'application ne lit pas les plans d'urbanisme.
- Les bâtiments voisins viennent d'OpenStreetMap, leurs hauteurs sont souvent approximatives.
- La carte et l'imagerie satellite nécessitent une connexion internet.

### Contact

Pour une démonstration, une licence ou une étude sur mesure : **[sud.israel@yahoo.fr](mailto:sud.israel@yahoo.fr)**

Le code source est privé. Ce dépôt est uniquement une vitrine.

---

## English

### What it does

1. Pick a city (179 cities and local councils, from Eilat to Kiryat Shmona) or type an address.
2. Place two poles, **A** and **B**, on the façade, on real satellite imagery, or type their exact coordinates (ITM, GPS or UTM).
3. Set the depth, number of floors and floor height.
4. Enter the maximum allowed height, taken from the plot's zoning plan (תב״ע).
5. The building appears in 3D on the real site, with a verdict: **Compliant** (with the remaining margin) or **Exceeds the limit** (with the number of floors to remove). The excess is shown in red.

### Who it is for

- **Investors**: quickly estimate a plot's potential (footprint, gross floor area, volume, possible floors) before going further.
- **Real estate agents**: show a client, in 3D and in the real neighbourhood, what can be built.
- **Individuals**: understand an extension or new-build project before meeting an architect.

### Features

- 3D view and plan view on high-resolution satellite imagery.
- Every Israeli city, with address search kept inside the chosen city.
- Precise pole coordinates in ITM (Israeli Transverse Mercator), GPS or UTM 36N, with keyboard fine-tuning (10 cm).
- Instant figures: distance, footprint, height, max floors, gross floor area, volume.
- Neighbouring buildings visible, transparent or hidden.
- "Open in GovMap" button to check cadastre and zoning at the same spot.
- Interface and tutorial in **French, English and Hebrew** (Hebrew right to left).
- One password-protected file that opens in the browser, no installation.

### Limits

- This is a **preliminary study** tool. It does not replace a building permit, nor the advice of an architect, surveyor or municipality.
- The maximum height is typed by the user from the תב״ע; the app does not read zoning plans.
- Neighbouring buildings come from OpenStreetMap, so their heights are often approximate.
- The map and satellite imagery need an internet connection.

### Contact

For a demo, a licence or a custom study: **[sud.israel@yahoo.fr](mailto:sud.israel@yahoo.fr)**

The source code is private. This repository is a showcase only.

---

<div dir="rtl">

## עברית

### מה האפליקציה עושה

1. בוחרים עיר (179 ערים ומועצות מקומיות, מאילת ועד קריית שמונה) או מקלידים כתובת.
2. ממקמים שני עמודים, **A** ו־**B**, על חזית הבניין, על גבי תצלום לוויין אמיתי, או מקלידים את הקואורדינטות המדויקות שלהם (רשת ישראל החדשה ITM, ‏GPS או UTM).
3. מגדירים עומק, מספר קומות וגובה קומה.
4. מזינים את הגובה המרבי המותר, מתוך התב״ע של המגרש.
5. הבניין מופיע בתלת־ממד במקומו האמיתי, עם תוצאה: **תואם** (עם המרווח שנותר) או **חורג מהמגבלה** (עם מספר הקומות שיש להוריד). החלק החורג מוצג באדום.

### למי זה מיועד

- **משקיעים**: הערכה מהירה של פוטנציאל המגרש (תכסית, שטח רצפה ברוטו, נפח, מספר קומות אפשרי).
- **מתווכים**: להראות ללקוח, בתלת־ממד ובשכונה האמיתית, מה ניתן לבנות.
- **אנשים פרטיים**: להבין פרויקט של תוספת בנייה או בנייה חדשה לפני הפגישה עם אדריכל.

### יכולות

- תצוגת תלת־ממד ותצוגת מבט על, על גבי תצלומי לוויין ברזולוציה גבוהה.
- כל ערי ישראל, חיפוש כתובת בתוך העיר שנבחרה.
- קואורדינטות מדויקות לעמודים ב־ITM, ‏GPS או UTM 36N, עם כוונון עדין במקלדת (10 ס״מ).
- חישובים מיידיים: מרחק, תכסית, גובה, מספר קומות מרבי, שטח רצפה ברוטו, נפח.
- בניינים שכנים: גלויים, שקופים או מוסתרים.
- כפתור "פתח ב־GovMap" לבדיקת גוש/חלקה וייעוד באותו מקום.
- ממשק ומדריך ב**עברית, אנגלית וצרפתית**.
- קובץ אחד מוגן בסיסמה, נפתח בדפדפן ללא התקנה.

### מגבלות

- זהו כלי **לבדיקה מקדימה** בלבד. הוא אינו מחליף היתר בנייה, ואינו מחליף אדריכל, מודד או את הרשות המקומית.
- הגובה המרבי מוזן על ידי המשתמש מתוך התב״ע; האפליקציה אינה קוראת תוכניות בניין עיר.
- הבניינים השכנים מגיעים מ־OpenStreetMap, ולכן הגבהים שלהם לרוב משוערים.
- המפה ותצלומי הלוויין דורשים חיבור לאינטרנט.

### יצירת קשר

להדגמה, רישיון או בדיקה מותאמת: **[sud.israel@yahoo.fr](mailto:sud.israel@yahoo.fr)**

קוד המקור פרטי. מאגר זה הוא לתצוגה בלבד.

</div>

---

<sub>Imagerie satellite / Satellite imagery: Google Maps (Airbus, CNES, Maxar Technologies). Données cartographiques / Map data: © OpenStreetMap contributors. Captures réalisées à Netivot. © 2026 — tous droits réservés / all rights reserved.</sub>
