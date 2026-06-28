# Snack &amp; Sfiz — sito B2C

Sito moderno e minimal a tema caramelle, frutta secca e dolciumi. Il checkout porta su **Shopify** (pagamento + aggiornamento inventario); tutto il resto (catalogo, collezioni, carrello, schede prodotto) vive qui.

## Struttura

- `index.html` — entry del sito (apre automaticamente il negozio). **Non modificare:** è solo il punto d'ingresso.
- `Snack e Sfiz.dc.html` — il sito vero e proprio (home, catalogo, collezioni, carrello, chi siamo). È il file da editare.
- `ProductCard.dc.html` — la card prodotto riusata in tutte le viste.
- `support.js` — runtime necessario (lasciare com'è).
- `assets/logo.png` — logo.
- `robots.txt`, `sitemap.xml`, `.well-known/security.txt` — file tecnici per SEO/sicurezza.
- `.nojekyll` — **necessario:** disattiva Jekyll su GitHub Pages (altrimenti la cartella `.well-known/` e parti del sito verrebbero rovinate).

## Deploy su GitHub Pages

1. Crea un repository e carica **tutti** i file di questa cartella (incluso `.nojekyll`).
2. Su GitHub: **Settings → Pages**.
3. In *Source* scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`. Salva.
4. Dopo ~1 minuto il sito è online su `https://<utente>.github.io/<repo>/`.

> Se i file `.nojekyll` o `.well-known/` non compaiono nel repo, abilita la visualizzazione dei file nascosti quando li carichi (iniziano con un punto).

## Dominio personalizzato (opzionale)

Per usare `www.snackesfiz.it`:
1. Aggiungi il dominio in **Settings → Pages → Custom domain** (crea un file `CNAME`).
2. Nel DNS del dominio punta il record a GitHub Pages.
3. Aggiorna gli URL in `sitemap.xml` e `robots.txt` se cambi dominio.

## Da completare prima del lancio

- Foto reali dei prodotti (ora ci sono placeholder).
- Catalogo completo: export CSV da **Shopify Admin → Prodotti → Esporta**.
- URL reali del checkout Shopify al posto della schermata dimostrativa.
- Pagine legali (privacy, spedizioni, termini, cookie).
