# Prompt: Transfer "Price color + Pricing Policy (Comp value) + Price style & Sale badge" to the LIVE theme

Copy everything below the line into Claude Code, opened in the root folder of the **live theme** (pulled with `shopify theme pull`).
This is the exact work already done and tested on the dev copy of the Smile Therapy Ireland theme (Refresh 1.0.0, Dawn-based).
The live theme should have the same architecture; Claude must check that first and adapt if a file differs.

---

You are working in a Shopify theme (Refresh, Dawn-based). Apply the changes below **exactly**, end to end.
They were already built and verified on the dev copy of this same theme. The live copy may have small merchant/app edits,
so for each file: open it, find the anchor text quoted below, and insert/replace there. If an anchor is missing, stop and tell me
what the file looks like instead of guessing. Do not change anything else. Do not commit. Do not push.

## 0. Rules for this theme (learned on the dev copy)

- **Line endings:** every file touched here is **LF** on disk (layouts included). Keep LF.
  - Git has `core.autocrlf=true`; **do not** use `git checkout -- <file>` / `git stash` to undo edits: that rewrites files as CRLF.
  - Git Bash `grep $'\r'` does not see CRs on this machine. Check line endings with Node instead:
    `node -e "const s=require('fs').readFileSync(process.argv[1],'utf8');console.log((s.match(/\r\n/g)||[]).length)" <file>`
- **JSON files start with a `/* ... */` comment header** (locales, settings_schema, settings_data). To validate, strip it first:
  `JSON.parse(text.replace(/^﻿?\/\*[\s\S]*?\*\//,''))`.
- Python is not installed; use Node for scripts.
- When inserting text with a regex, match indentation with `[ \t]*`, never `\s*` (it swallows the previous blank line).
- `config/settings_data.json`: **do not touch on the live theme** (see step 9).
- Product info wrapper class is `.product__info-wrapper`, container is `.product__info-container`. Price container that is
  re-rendered on variant change is `#price-{{ section.id }}` (`assets/global.js` → `renderProductInfo()` replaces its innerHTML).
- `assets/component-price.css` and `assets/section-main-product.css` are loaded inside the section (after `custom.css` in `<head>`),
  so the CSS below wins by specificity, not by order. Keep the selectors exactly as given.

## 1. Inspect first

1. `grep -rn "render 'price'" sections snippets` → expect `sections/main-product.liquid`, `sections/featured-product.liquid`,
   `sections/predictive-search.liquid`, `snippets/card-product.liquid` (x2). Only main-product gets the new parameter.
2. `grep -rn "sale_badge_color_scheme" snippets sections layout config` → expect `snippets/price.liquid` (1),
   `snippets/card-product.liquid` (2), `config/settings_schema.json`.
3. `grep -ln -- "--badge-corner-radius" layout/*.liquid` → expect 7 layouts: `password.liquid`, `theme.gem-layout-none.liquid`,
   `theme.gempages.blank.liquid`, `theme.gempages.footer.liquid`, `theme.gempages.header.liquid`, `theme.liquid`, `theme_20230623.liquid`.
   Use whatever the live theme actually has.
4. In `assets/custom.css`, find the hardcoded red price rules (step 7a).
5. Check whether the Price block in `sections/main-product.liquid` already has an `alignment` setting (it did not on dev; if it does, remove it,
   its `locales/en.default.schema.json` text under `sections.main-product.blocks.price.settings`, any `price-block--left/center/right` class/CSS).

## 2. `config/settings_schema.json`

**2a. Colors** — at the end of the `t:settings_schema.colors.name` group, after the `gradient_background_2` setting, add:
```json
      {
        "type": "header",
        "content": "t:settings_schema.colors.settings.header__price.content"
      },
      {
        "type": "color",
        "id": "colors_price_regular",
        "default": "#FF0000",
        "label": "t:settings_schema.colors.settings.colors_price_regular.label",
        "info": "t:settings_schema.colors.settings.colors_price_regular.info"
      },
      {
        "type": "color",
        "id": "colors_price_sale",
        "default": "#FF0000",
        "label": "t:settings_schema.colors.settings.colors_price_sale.label",
        "info": "t:settings_schema.colors.settings.colors_price_sale.info"
      },
      {
        "type": "color",
        "id": "colors_price_compare",
        "default": "#686868",
        "label": "t:settings_schema.colors.settings.colors_price_compare.label",
        "info": "t:settings_schema.colors.settings.colors_price_compare.info"
      }
```
(`#FF0000` matches the old hardcoded `color: red`, so the store looks the same.)

**2b. Badges** — in `badge_corner_radius` change `"step": 2` → `"step": 1` and `"default": 40` → `"default": 5` (keep min 0 / max 40).
Replace the whole `sale_badge_color_scheme` select (right after it, before `sold_out_badge_color_scheme`) with:
```json
      {
        "type": "color",
        "id": "sale_badge_background",
        "default": "#EB001B",
        "label": "t:settings_schema.badges.settings.sale_badge_background.label"
      },
      {
        "type": "color",
        "id": "sale_badge_text",
        "default": "#FFFFFF",
        "label": "t:settings_schema.badges.settings.sale_badge_text.label"
      },
```

**2c. Pricing Policy** — new group right after the `t:settings_schema.currency_format.name` group (before Cart):
```json
  {
    "name": "t:settings_schema.pricing_policy.name",
    "settings": [
      {
        "type": "checkbox",
        "id": "enable_pricing_policy",
        "label": "t:settings_schema.pricing_policy.settings.enable_pricing_policy.label",
        "info": "t:settings_schema.pricing_policy.settings.enable_pricing_policy.info",
        "default": true
      },
      {
        "type": "text",
        "id": "pricing_policy_title",
        "label": "t:settings_schema.pricing_policy.settings.pricing_policy_title.label",
        "info": "t:settings_schema.pricing_policy.settings.pricing_policy_title.info",
        "visible_if": "{{ settings.enable_pricing_policy }}"
      },
      {
        "type": "text",
        "id": "pricing_policy_subheading",
        "label": "t:settings_schema.pricing_policy.settings.pricing_policy_subheading.label",
        "info": "t:settings_schema.pricing_policy.settings.pricing_policy_subheading.info",
        "default": "Comparable Value",
        "visible_if": "{{ settings.enable_pricing_policy }}"
      },
      {
        "type": "richtext",
        "id": "pricing_policy_content",
        "label": "t:settings_schema.pricing_policy.settings.pricing_policy_content.label",
        "default": "<p>Comp value represents the price that we, or other retailers, have offered for the product or the estimated market price for comparable products elsewhere. As prices often fluctuate, we cannot guarantee that the comp value price reflects the prevailing market price at any given time.</p>",
        "visible_if": "{{ settings.enable_pricing_policy }}"
      },
      {
        "type": "select",
        "id": "pricing_policy_alignment",
        "options": [
          {
            "value": "left",
            "label": "t:settings_schema.pricing_policy.settings.pricing_policy_alignment.options__1.label"
          },
          {
            "value": "center",
            "label": "t:settings_schema.pricing_policy.settings.pricing_policy_alignment.options__2.label"
          },
          {
            "value": "right",
            "label": "t:settings_schema.pricing_policy.settings.pricing_policy_alignment.options__3.label"
          },
          {
            "value": "justify",
            "label": "t:settings_schema.pricing_policy.settings.pricing_policy_alignment.options__4.label"
          }
        ],
        "label": "t:settings_schema.pricing_policy.settings.pricing_policy_alignment.label",
        "info": "t:settings_schema.pricing_policy.settings.pricing_policy_alignment.info",
        "default": "justify",
        "visible_if": "{{ settings.enable_pricing_policy }}"
      }
    ]
  },
```

## 3. `locales/en.default.schema.json` (under `settings_schema`)

- `badges.settings`: after `sold_out_badge_color_scheme` add
  `"sale_badge_background": { "label": "Sale badge background" }`, `"sale_badge_text": { "label": "Sale badge text" }`.
  Keep the old `sale_badge_color_scheme` key.
- `colors.settings`: after `gradient_background_2` add
  - `"header__price": { "content": "Price color" }`
  - `"colors_price_regular": { "label": "Regular price", "info": "Used when a product is not on sale." }`
  - `"colors_price_sale": { "label": "Sale price", "info": "Used for the discounted price when a product is on sale." }`
  - `"colors_price_compare": { "label": "Compare-at price", "info": "Used for the crossed-out original price." }`
- New `pricing_policy` object after `currency_format`:
```json
    "pricing_policy": {
      "name": "Pricing Policy",
      "settings": {
        "enable_pricing_policy": {
          "label": "Enable Pricing Policy",
          "info": "Shows a \"Comp value\" link with a popup under the price on product pages. Only appears when the product has a compare-at price."
        },
        "pricing_policy_title": {
          "label": "Popup heading",
          "info": "Leave blank to use the translated \"Pricing Policy\" text for each language."
        },
        "pricing_policy_subheading": {
          "label": "Popup sub heading",
          "info": "Shown under the popup heading. Leave blank to hide."
        },
        "pricing_policy_content": {
          "label": "Popup content"
        },
        "pricing_policy_alignment": {
          "label": "Content alignment",
          "info": "Aligns the popup content only. Heading and sub heading always stay left.",
          "options__1": {
            "label": "Left"
          },
          "options__2": {
            "label": "Center"
          },
          "options__3": {
            "label": "Right"
          },
          "options__4": {
            "label": "Justify"
          }
        }
      }
    },
```

## 4. Storefront locales (`locales/*.json`, not `*.schema.json`) — all 31 files

In `products.product.price`, after `"unit_price": "..."` (8-space indent; note `nl.json` has a second, unrelated `unit_price`
much further down — only edit the one directly after `"sale_price"`), add `comp_value` and `pricing_policy`.
On dev this was done with a Node regex on `"sale_price": "...",\n        "unit_price": "..."` and then each file was JSON-validated.

| Locale | `comp_value` | `pricing_policy` |
|---|---|---|
| en.default | Comp value | Pricing Policy |
| bg-BG | Сравнителна стойност | Ценова политика |
| cs | Srovnávací hodnota | Cenová politika |
| da | Sammenligningsværdi | Prispolitik |
| de | Vergleichswert | Preisrichtlinie |
| el | Συγκριτική αξία | Πολιτική τιμών |
| es | Valor comparativo | Política de precios |
| fi | Vertailuarvo | Hinnoittelukäytäntö |
| fr | Valeur comparative | Politique tarifaire |
| hr-HR | Usporedna vrijednost | Politika cijena |
| hu | Összehasonlító érték | Árazási szabályzat |
| id | Nilai pembanding | Kebijakan harga |
| it | Valore comparativo | Politica dei prezzi |
| ja | 比較価格 | 価格ポリシー |
| ko | 비교 가격 | 가격 정책 |
| lt-LT | Palyginamoji vertė | Kainodaros politika |
| nb | Sammenligningsverdi | Prispolicy |
| nl | Vergelijkingswaarde | Prijsbeleid |
| pl | Wartość porównawcza | Polityka cenowa |
| pt-BR | Valor comparativo | Política de preços |
| pt-PT | Valor comparativo | Política de preços |
| ro-RO | Valoare comparativă | Politica de prețuri |
| ru | Сравнительная стоимость | Ценовая политика |
| sk-SK | Porovnávacia hodnota | Cenová politika |
| sl-SI | Primerjalna vrednost | Cenovna politika |
| sv | Jämförelsevärde | Prispolicy |
| th | มูลค่าเปรียบเทียบ | นโยบายราคา |
| tr | Karşılaştırma değeri | Fiyatlandırma politikası |
| vi | Giá trị so sánh | Chính sách giá |
| zh-CN | 参考价值 | 定价政策 |
| zh-TW | 參考價值 | 定價政策 |

If the live theme has a locale file not in this list, translate the two strings for it too.

## 5. Layouts

In **every** layout that has `--badge-corner-radius`, directly after that line (same indentation) add:
```liquid
        --sale-badge-background: {{ settings.sale_badge_background | default: '#EB001B' }};
        --sale-badge-text: {{ settings.sale_badge_text | default: '#FFFFFF' }};
```
In `layout/theme.liquid` only, also add after those two lines:
```liquid

        --color-price-regular: {{ settings.colors_price_regular | default: '#FF0000' }};
        --color-price-sale: {{ settings.colors_price_sale | default: '#FF0000' }};
        --color-price-compare: {{ settings.colors_price_compare | default: '#686868' }};
```

## 6. Liquid

**6a. `snippets/price.liquid`**
- Header comment, after the `price_class` line:
  ```
      - pricing_policy_modal: {String} ID of the Pricing Policy modal-dialog. When set (main product page only),
        a "Comp value" link that opens it is shown under the compare-at price (optional)
  ```
- Replace `{%- if show_badges %} price--show-badge{% endif -%}">` with:
  ```liquid
    {%- if show_badges %} price--show-badge{% endif -%}
    {%- if pricing_policy_modal != blank and settings.enable_pricing_policy and compare_at_price > price %} price--has-comp-value{% endif -%}">
  ```
- Inside `.price__sale`, the compare-at `<s>` is wrapped in a plain `<span>...</span>`. Replace that `<span>` / `</span>` with
  `<div class="price__compare">` / `</div>` and put the trigger right after the `</s>`:
  ```liquid
          <div class="price__compare">
            <s class="price-item price-item--regular">
              {% if settings.currency_code_enabled %}
                {{ compare_at_price | money_with_currency }}
              {% else %}
                {{ compare_at_price | money }}
              {% endif %}
            </s>
            {%- if pricing_policy_modal != blank and settings.enable_pricing_policy and compare_at_price > price -%}
              <modal-opener class="pricing-policy__opener no-js-hidden" data-modal="#{{ pricing_policy_modal }}">
                <button type="button" class="pricing-policy__button" aria-haspopup="dialog">
                  {{- 'products.product.price.comp_value' | t -}}
                  <svg class="pricing-policy__icon" aria-hidden="true" focusable="false" width="14" height="14" viewBox="0 0 16 16" fill="none">
                    <circle cx="8" cy="8" r="7.25" stroke="currentColor" stroke-width="1.5"/>
                    <path d="M8 7v4.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
                    <circle cx="8" cy="4.75" r="0.9" fill="currentColor"/>
                  </svg>
                </button>
              </modal-opener>
            {%- endif -%}
          </div>
  ```
- Sale badge: `class="badge price__badge-sale color-{{ settings.sale_badge_color_scheme }}"` → `class="badge price__badge-sale badge--sale"`.
  Leave the Sold out badge unchanged.

**6b. `snippets/card-product.liquid`** — both Sale badges:
`color-{{ settings.sale_badge_color_scheme }}` → `badge--sale` (2 places). Leave Sold out badges unchanged.

**6c. `sections/main-product.liquid`**
- Very top of the file, before `<section id="MainProduct-{{ section.id }}"`:
  ```liquid
  {%- liquid
    assign show_pricing_policy = false
    assign pricing_policy_modal_id = ''
    if settings.enable_pricing_policy
      for variant in product.variants
        if variant.compare_at_price > variant.price
          assign show_pricing_policy = true
          break
        endif
      endfor
    endif
    if show_pricing_policy
      assign pricing_policy_modal_id = 'PricingPolicyModal-' | append: section.id
      assign pricing_policy_title = settings.pricing_policy_title
      if pricing_policy_title == blank
        assign pricing_policy_title = 'products.product.price.pricing_policy' | t
      endif
    endif
  -%}
  ```
- `{%- when 'price' -%}` block: add `price-block` to the price wrapper only (not the `product__tax` div), and pass the modal id:
  ```liquid
              <div class="no-js-hidden price-block" id="price-{{ section.id }}" role="status" {{ block.shopify_attributes }}>
                {%- render 'price', product: product, use_variant: true, show_badges: true, price_class: 'price--large', pricing_policy_modal: pricing_policy_modal_id -%}
  ```
- Right after the `{%- for block in popups -%} ... {%- endfor -%}` loop (the existing `PopupModal-` modal-dialogs), add:
  ```liquid

    {%- if show_pricing_policy -%}
      <modal-dialog id="{{ pricing_policy_modal_id }}" class="product-popup-modal pricing-policy-modal">
        <div role="dialog" aria-label="{{ pricing_policy_title | escape }}" aria-modal="true" class="product-popup-modal__content" tabindex="-1">
          <button id="ModalClose-PricingPolicy-{{ section.id }}" type="button" class="product-popup-modal__toggle" aria-label="{{ 'accessibility.close' | t }}">{% render 'icon-close' %}</button>
          <div class="product-popup-modal__content-info">
            <h2 class="h2">{{ pricing_policy_title }}</h2>
            {%- if settings.pricing_policy_subheading != blank -%}
              <p class="pricing-policy-modal__subheading">{{ settings.pricing_policy_subheading | escape }}</p>
            {%- endif -%}
            <div class="rte pricing-policy-modal__content--{{ settings.pricing_policy_alignment | default: 'justify' }}">{{ settings.pricing_policy_content }}</div>
          </div>
        </div>
      </modal-dialog>
    {%- endif -%}
  ```
  (Close button id must start with `ModalClose-`: `ModalDialog` in `global.js` looks for `[id^="ModalClose-"]`.)
- The `price` block schema stays with no settings (`type`, `name`, `limit: 1`).

## 7. CSS

**7a. `assets/custom.css` — remove the hardcoded reds.** Replace:
```css
.card__information span.price-item.price-item--sale.price-item--last {
  color: red;
}

.price .price-item {
  font-size: 22px;
  color: red;
  font-weight: bold;
}
```
with:
```css
/* Price colors come from Theme settings > Colors > Price color (see bottom of this file) */
.price .price-item {
  font-size: 22px;
  font-weight: bold;
}
```
Keep `.card__information .price.price--on-sale { font-size: 22px; font-weight: bold; }` and
`.product__info-wrapper .price .price-item { font-size: 22px; }` as they are.

**7b. Append to the end of `assets/custom.css`:**
```css
/* =========================================================
   Price color (Theme settings > Colors > Price color)
   ========================================================= */
.price .price__regular .price-item--regular {
  color: var(--color-price-regular);
}

.price .price__sale .price-item--sale {
  color: var(--color-price-sale);
}

.price.price--on-sale .price__sale .price-item--regular {
  color: var(--color-price-compare);
}

/* =========================================================
   Price layout: bold price, compare-at price (and "Comp value") stacked on its right
   ========================================================= */
.price.price--on-sale .price__sale {
  display: inline-flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.4rem 1rem;
}

.price .price__sale .price-item {
  margin: 0;
}

.price .price__compare {
  display: inline-flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.2rem;
  line-height: 1;
}

.price.price--on-sale .price__compare .price-item--regular {
  font-size: 15px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1;
  margin: 0;
  text-decoration-thickness: 1px;
}

.price .price__compare .pricing-policy__button {
  margin: 0;
  padding: 0;
  min-height: 0;
  font-size: 14px;
  line-height: 1;
  gap: 0.4rem;
  color: var(--color-price-compare);
}

.price .price__compare .pricing-policy__button:hover {
  color: var(--color-price-compare);
  opacity: 0.75;
}

/* Product page price */
.product__info-wrapper .price {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.6rem 1.2rem;
}

.product__info-wrapper .price .price-item--sale,
.product__info-wrapper .price .price__regular .price-item--regular {
  font-size: 30px;
  font-weight: 700;
  letter-spacing: 0;
  line-height: 1.1;
}

.product__info-wrapper .price.price--on-sale .price__sale {
  gap: 0.4rem 1rem;
}

.product__info-wrapper .price.price--on-sale .price__compare .price-item--regular {
  font-size: 24px;
}

.product__info-wrapper .price .price__compare .pricing-policy__button {
  font-size: 12px;
}

/* Product page, on sale: price + compare-at side by side, Sale badge on the right,
   "Comp value" on its own line below (placed under the compare-at price by the rules further down).
   The wrappers become display: contents so the prices, badges and Comp value link share one grid. */
.product__info-wrapper .price.price--on-sale {
  display: grid;
  grid-template-columns: auto auto;
  grid-auto-columns: auto;
  justify-content: start;
  align-items: baseline;
  gap: 0 10px;
}

.product__info-wrapper .price.price--on-sale .price__container,
.product__info-wrapper .price.price--on-sale .price__sale,
.product__info-wrapper .price.price--on-sale .price__compare {
  display: contents;
}

.product__info-wrapper .price.price--on-sale .price-item--sale {
  grid-column: 1;
  grid-row: 1;
  line-height: 1;
}

.product__info-wrapper .price.price--on-sale .price__compare .price-item--regular {
  grid-column: 2;
  grid-row: 1;
  font-weight: 400;
  line-height: 1;
  text-decoration-thickness: 2px;
}

/* badge never makes the price row taller; 10px + 2px = 12px gap from the compare-at price */
.product__info-wrapper .price.price--on-sale .price__badge-sale,
.product__info-wrapper .price.price--on-sale .price__badge-sold-out {
  grid-row: 1;
  align-self: center;
  justify-self: start;
  margin-block: -1rem;
  margin-left: 2px;
}

/* must not widen the price column */
.product__info-wrapper .price.price--on-sale .pricing-policy__opener {
  grid-row: 2;
  grid-column: 1;
  justify-self: start;
  margin-top: -0.4rem;
  width: 0;
  white-space: nowrap;
}

.product__info-wrapper .price.price--on-sale .unit-price {
  grid-row: 3;
  grid-column: 1 / -1;
}

/* =========================================================
   Sale badge (Theme settings > Badges: background + text color)
   ========================================================= */
.badge.badge--sale {
  background-color: var(--sale-badge-background, #EB001B);
  border-color: var(--sale-badge-background, #EB001B);
  color: var(--sale-badge-text, #FFFFFF);
  font-size: 1.6rem;
  font-weight: 600;
  letter-spacing: 0;
  line-height: 1;
  padding: 0.65rem 1rem;
}

.price .badge.badge--sale {
  vertical-align: middle;
}

@media screen and (max-width: 749px) {
  .card .badge.badge--sale {
    font-size: 1.4rem;
    padding: 0.55rem 0.9rem;
  }
}

/* Product page: "Sold out" as a real badge (same size/shape as Sale; colors from
   Theme settings > Badges > Sold out badge color scheme), centered with the prices.
   section-main-product.css makes it transparent plain text otherwise. */
.product__info-wrapper .price.price--sold-out .price__badge-sold-out {
  background-color: rgb(var(--color-badge-background));
  border-color: rgba(var(--color-badge-border), var(--alpha-badge-border));
  color: rgb(var(--color-foreground));
  font-size: 1.6rem;
  font-weight: 600;
  letter-spacing: 0;
  line-height: 1;
  padding: 0.65rem 1rem;
  align-self: center;
  white-space: nowrap;
}

/* =========================================================
   "Comp value" link shown: big price | 18px compare-at with "Comp value" right under it (no gap) | badge.
   Price, stack and badge are vertically centered.
   ========================================================= */
.product__info-wrapper .price-block .price.price--has-comp-value {
  align-items: center;
}

.product__info-wrapper .price-block .price.price--has-comp-value .price-item--sale {
  grid-row: 1 / span 2;
}

.product__info-wrapper .price-block .price.price--has-comp-value .price__compare .price-item--regular {
  font-size: 18px;
  text-decoration-thickness: 1px;
  align-self: end;
}

.product__info-wrapper .price-block .price.price--has-comp-value .pricing-policy__opener {
  grid-column: 2;
  width: auto;
  margin-top: -2px;
  align-self: start;
}

.product__info-wrapper .price-block .price.price--has-comp-value .price__badge-sale,
.product__info-wrapper .price-block .price.price--has-comp-value .price__badge-sold-out {
  grid-column: 3;
  grid-row: 1 / span 2;
  margin-block: 0;
}

/* Product page: 15px space below the Price block (every info block has margin: 10px 0),
   so the button/app content under it never overlaps the prices. */
.product__info-container > .price-block {
  margin-bottom: 15px;
}

.product__info-container > .price-block + *:not(.product__tax) {
  margin-top: 15px;
}

/* The tax note is pulled up with -1.4rem, which also pulls everything after it over the price;
   keep it just under the price instead. */
.product__info-container > .price-block + .product__tax {
  margin-top: -10px;
}
```

**7c. Append to the end of `assets/component-price.css`:**
```css

/* Pricing Policy: "Comp value" trigger (base styles; custom.css places it under the compare-at price and sets its color/size) */
.pricing-policy__opener {
  display: block;
}

.pricing-policy__button {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0;
  margin: 0.2rem 0 0;
  background: none;
  border: 0;
  cursor: pointer;
  font-family: inherit;
  font-size: 1.4rem;
  font-weight: normal;
  line-height: 1.4;
  letter-spacing: 0;
  color: rgba(var(--color-foreground), 0.65);
}

.pricing-policy__button:hover {
  color: rgb(var(--color-foreground));
}

.pricing-policy__icon {
  flex-shrink: 0;
}

/* Pricing Policy popup: 25% black overlay, white 732px card with 25px corners,
   centered on screen (both axes), navy #0E1B4D text, 16px/25px type, bold X top right */
.pricing-policy-modal {
  background: rgba(0, 0, 0, 0.25);
}

.pricing-policy-modal .product-popup-modal__content {
  position: absolute;
  top: 50%;
  left: 50%;
  margin: 0;
  width: calc(100% - 3rem);
  max-width: 732px;
  height: auto;
  min-height: 0;
  max-height: calc(100vh - 4rem);
  max-height: calc(100dvh - 4rem);
  overflow: auto;
  padding: 56px 24px 40px;
  border: 0;
  border-radius: 25px;
  background-color: #ffffff;
  color: #0e1b4d;
  font-family: var(--font-body-family);
}

@media screen and (min-width: 750px) {
  .pricing-policy-modal .product-popup-modal__content {
    width: calc(100% - 6rem);
    min-height: 377px;
    padding: 67px 63px 63px;
  }
}

.pricing-policy-modal .product-popup-modal__toggle {
  position: absolute;
  top: 10px;
  right: 18px;
  margin: 0;
  padding: 0;
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 0;
  background: none;
  color: #0e1b4d;
  cursor: pointer;
}

.pricing-policy-modal .product-popup-modal__toggle .icon {
  width: 18px;
  height: 18px;
}

/* bolder X */
.pricing-policy-modal .product-popup-modal__toggle .icon path {
  stroke: currentColor;
  stroke-width: 0.8px;
}

.pricing-policy-modal .product-popup-modal__toggle:hover {
  color: #0e1b4d;
  opacity: 0.7;
}

.pricing-policy-modal .product-popup-modal__content-info {
  padding-right: 0;
}

.pricing-policy-modal .product-popup-modal__content-info > .h2 {
  margin: 0 0 32px;
  font-family: var(--font-body-family);
  font-size: 16px;
  font-weight: 700;
  line-height: 25px;
  letter-spacing: 0;
  color: #0e1b4d;
}

.pricing-policy-modal .rte,
.pricing-policy-modal .rte p {
  font-size: 16px;
  line-height: 25px;
  letter-spacing: 0;
  color: #0e1b4d;
}

.pricing-policy-modal .rte p {
  margin: 0 0 25px;
}

.pricing-policy-modal .rte > :last-child {
  margin-bottom: 0;
}

.pricing-policy-modal .rte strong {
  font-weight: 700;
  color: #0e1b4d;
}

/* Heading + sub heading: always left (not affected by the Content alignment setting) */
.pricing-policy-modal .product-popup-modal__content-info > .h2,
.pricing-policy-modal .pricing-policy-modal__subheading {
  text-align: left;
}

/* Sub heading: same look as the heading (16px bold, 32px bottom space) */
.pricing-policy-modal .pricing-policy-modal__subheading {
  margin: 0 0 32px;
  font-family: var(--font-body-family);
  font-size: 16px;
  font-weight: 700;
  line-height: 25px;
  letter-spacing: 0;
  color: #0e1b4d;
}

/* Popup content alignment only (Theme settings > Pricing Policy > Content alignment) */
.pricing-policy-modal .pricing-policy-modal__content--left,
.pricing-policy-modal .pricing-policy-modal__content--left * {
  text-align: left;
}

.pricing-policy-modal .pricing-policy-modal__content--center,
.pricing-policy-modal .pricing-policy-modal__content--center * {
  text-align: center;
}

.pricing-policy-modal .pricing-policy-modal__content--right,
.pricing-policy-modal .pricing-policy-modal__content--right * {
  text-align: right;
}

.pricing-policy-modal .pricing-policy-modal__content--justify,
.pricing-policy-modal .pricing-policy-modal__content--justify * {
  text-align: justify;
}

/* Smooth open/close (no jump) */
.pricing-policy-modal {
  transition: opacity 0.3s ease, visibility 0s linear 0.3s, z-index 0s linear 0.3s;
}

.pricing-policy-modal[open] {
  transition: opacity 0.3s ease, visibility 0s linear 0s, z-index 0s linear 0s;
}

.pricing-policy-modal .product-popup-modal__content {
  transform: translate(-50%, calc(-50% + 2rem)) scale(0.97);
  transition: transform 0.3s cubic-bezier(0.2, 0.8, 0.2, 1);
}

.pricing-policy-modal[open] .product-popup-modal__content {
  transform: translate(-50%, -50%) scale(1);
}

/* Stop the page shifting sideways when the scrollbar is hidden */
html {
  scrollbar-gutter: stable;
}

@media (prefers-reduced-motion: reduce) {
  .pricing-policy-modal,
  .pricing-policy-modal[open],
  .pricing-policy-modal .product-popup-modal__content {
    transition: none;
  }
}
```

## 8. Validate

1. Every JSON file touched parses (strip the `/* */` header first) — `config/settings_schema.json`, all `locales/*.json`.
2. `grep -rn "sale_badge_color_scheme" --include=*.liquid .` returns nothing.
3. Line endings unchanged (LF) on every touched file (check with Node, see step 0).
4. `shopify theme check`: compare against a baseline of the untouched theme. Expected new results only:
   `MatchingTranslations` for the non-English `*.schema.json` files (acceptable) and the pre-existing
   `LiquidComplexity` warning on `sections/main-product.liquid` going from ~180 to ~186. Anything else → fix it.

## 9. Do NOT touch `config/settings_data.json` on live

Live settings stay as the merchant saved them. After upload, in the Theme Editor:
- **Theme settings → Badges → Corner radius**: set to **5px** (the live store currently saves 0, the new default 5 only applies to fresh installs).
- **Theme settings → Badges**: Sale badge background `#EB001B`, text `#FFFFFF` (defaults, check they show).
- **Theme settings → Colors → Price color**: defaults red / red / `#686868`.
- **Theme settings → Pricing Policy**: **Enable Pricing Policy** is on by default, so the "Comp value" link goes live with the theme (untick it to hide); edit heading / sub heading / content / content alignment if needed. Content alignment is Left / Center / Right / Justify, default **Justify**, and only affects the popup content; heading + sub heading stay left. If the live theme already saved a value for either setting, the saved value wins over the new default: set it by hand.

## 10. Final checks (preview before publish)

- Feature off → no "Comp value" link and no `PricingPolicyModal-` markup on the product page.
- Feature on + variant with compare-at price → `Comp value ⓘ` right under the 18px crossed-out price, compare-at color,
  popup opens centered, closes with ×, Esc and click outside, page doesn't shift.
- Popup sub heading: default "Comparable Value"; blank → no sub heading markup. Heading and sub heading are both 16px bold with 32px space below each.
- Fresh settings: Pricing Policy is enabled and Content alignment is Justify.
- Content alignment left/center/right/justify changes only the popup content text; heading and sub heading stay left.
- Switching to a variant without compare-at price hides the link; switching back shows it, layout stays.
- Product page: 30px bold price; no link → compare-at 24px on the same line; red Sale badge with white text, vertically centered.
- Product cards: 22px bold sale price + 15px crossed-out price, red Sale badge. No "Comp value" on cards / search / featured product.
- Price colors change with the three color settings; with defaults the store looks the same as before (except the crossed-out
  price is now `#686868` grey instead of 75% text color).
- Do not commit, do not push. Tell me what changed per file.

## Changelog

- 2026-12-13: Added **Popup sub heading** (`pricing_policy_subheading`, text, optional) under Popup heading. Alignment now applies to the popup content only (`.rte.pricing-policy-modal__content--{left|center|right}`); heading and sub heading are always left. Updated sections 2c, 3, 6c, 7c, 9, 10.
- 2026-12-13: Sub heading default is **"Comparable Value"**; removed the `<p><strong>Comparable Value</strong></p>` line from the content default so it doesn't show twice. Heading and sub heading are now both 16px / 700 / line-height 25px with `margin-bottom: 32px` (removed the `--has-sub` class and 5px rule). Updated sections 2c, 3, 6c, 7c, 10.
- 2026-12-17: **Enable Pricing Policy** is now on by default (`"default": true`). Alignment is renamed **Content alignment** and has a new **Justify** option, which is the default: `pricing_policy_alignment` changed from `text_alignment` (only supports left/center/right) to `select` with left / center / right / justify (same setting id), plus `options__1`-`options__4` labels, a `--justify` CSS rule and the Liquid fallback `'justify'`. Updated sections 2c, 3, 6c, 7c, 9, 10.
