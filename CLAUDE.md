# CLAUDE.md — Edicola di Cele

Briefing operativo per lo sviluppo del tema Shopify. Leggere prima di ogni intervento.

## Stack tecnico
- **Piattaforma:** Shopify (development store)
- **Tema base:** Dawn 15.4.1 (questa cartella È il tema)
- **Toolchain:** Node v24 / npm 11 / Shopify CLI 3.94.3
- **CLI autenticata come:** info@meraviglialab.com (org Partners "meraviglia")
- **Linguaggi:** Liquid, CSS, JavaScript vanilla (NO jQuery)

## Dati store / comandi
- **Store:** edicola-di-cele.myshopify.com
- **Password storefront** (serve al dev server): `pawnge`
- **Avvio server dev:**
  ```bash
  shopify theme dev --store=edicola-di-cele.myshopify.com --store-password=pawnge
  ```
- **Anteprima locale:** http://127.0.0.1:9292
  (lasciare il server attivo: ogni modifica salvata si riflette nel browser)

## Convenzioni di sviluppo (rispettare SEMPRE)
- **Sezioni custom:** sempre in `/sections/` con prefisso `custom-`
- **Schema JSON:** ogni sezione custom deve avere schema con label in **italiano**
- **File Dawn originali:** NON modificarli mai — lavorare solo su file `custom-*`
- **CSS:** custom properties (variabili) in `assets/base.css`
- **JavaScript:** vanilla, no librerie esterne
- **Commenti nel codice:** tutti in **italiano**

## Workflow
1. Modifica file Liquid/CSS/JS
2. Salva → il dev server fa sync automatico
3. Verifica in browser su http://127.0.0.1:9292

---

# Brand — Edicola di Cele

> Sezioni da riempire insieme al cliente. Aggiornare man mano che le scelte si consolidano.

## Cosa vende lo store
- **Cartoleria e stampe:** quaderni, poster, illustrazioni, cartoline, cancelleria
- **Libri / editoria:** libri, fanzine, edizioni speciali

## Palette colori
Ispirata alle reference visive del brand (mood editoriale, chiaro e caldo).
Valori da leggere come punto di partenza, ritoccabili.

| Ruolo | Variabile | Hex | Note |
|-------|-----------|-----|------|
| Sfondo | `--colore-sfondo` | `#F3EEE4` | Crema caldo, fondale dominante |
| Testo | `--colore-testo` | `#2A2A28` | Inchiostro scuro, quasi nero |
| Primario | `--colore-primario` | `#1F3A4D` | Blu profondo / navy |
| Secondario | `--colore-secondario` | `#A7BBC4` | Azzurro polvere |
| Accento | `--colore-accento` | `#C5A24E` | Oro caldo |

Le variabili vivranno in `assets/base.css` come custom properties:
```css
:root {
  --colore-sfondo: #F3EEE4;
  --colore-testo: #2A2A28;
  --colore-primario: #1F3A4D;
  --colore-secondario: #A7BBC4;
  --colore-accento: #C5A24E;
}
```

## Tipografia
- **Font titoli:** "The Season" (serif elegante ad alto contrasto).
  Fallback se non disponibile: serif simile (es. Cormorant Garamond / Playfair Display) → `serif`.
- **Font corpo:** Arial → `Helvetica, sans-serif`.

## Estetica / stile visivo
**Editoriale-contemporaneo.** Griglie pulite, molto spazio bianco/crema,
fotografia forte e protagonista, gerarchia tipografica chiara. Sensazione da
magazine moderno: ordinato, raffinato, caldo. Reference: campagne skincare e
profumeria con fondali chiari, prodotto al centro, palette tenue.

## Cosa evitare
- Eccesso di colori accesi o contrasti pop
- Layout affollati / poco respiro
- Effetti grafici pesanti o "rumorosi" (ombre forti, gradienti vistosi)
