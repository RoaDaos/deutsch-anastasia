# Deutsch mit Anastasia

Aplicație pentru copii care învață germana pornind de la română, făcută pentru pregătirea testului de germană de la școala din Austria.

## Ce face
- **Învață** – cartonașe cu poze; vocea spune cuvântul în germană, apoi în română.
- **Vorbește** – copilul vede poza, spune cuvântul la microfon, iar aplicația îl corectează cu voce („Nicht ganz. Das ist der Hase…”). Verifică și articolul (der/die/das).
- **Arată-mi** – vocea spune „Zeig mir: der Hase”, copilul alege poza corectă.
- Categorii: animale, culori, numere, familie, corp, mâncare, școală, haine, fructe și legume, animale sălbatice, forme, jucării, acasă, natura, vehicule, verbe, emoții, întrebări de test (196 de cuvinte + 8 întrebări).
- Stele de recompensă, păstrate pe telefon.
- Vocea: „Lumi” (ElevenLabs), o voce veselă de personaj pentru copii. Înregistrările sunt în folderul `audio`.

## Instalare pe telefon
1. Deschide linkul aplicației în **Chrome** (Android) sau **Safari** (iPhone).
2. Android: meniul ⋮ → **Adaugă pe ecranul de pornire / Instalează aplicația**.
   iPhone: butonul Partajare → **Adaugă pe ecranul principal**.
3. La primul „Vorbește”, permite accesul la **microfon**.

Pentru voce în germană, telefonul trebuie să aibă vocea germană instalată (Android: Setări → Text în vorbire → Google → limba Germană).

## Fișiere
- `index.html` – toată aplicația
- `manifest.json`, `sw.js`, `icon-*.png` – pentru instalare și funcționare offline

Cuvintele se adaugă în `index.html`, în lista `CATS`.
