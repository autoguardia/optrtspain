# Lovable initial build prompt — La Tienda Lunar

This is the first prompt to paste into a brand-new Lovable project after the founder creates/connects the project. Build only the public landing/catalog MVP. Do not add a database, authentication, payment integration, WhatsApp automation or admin panel in this first pass.

---

## MASTER PROMPT (Spanish UI, copy/paste)

Create a polished, mobile-first Spanish-language website for **La Tienda Lunar**, a consumer brand focused on tarot, astrology, self-reflection, personalized readings and carefully selected digital and physical products.

### 1. Business positioning

La Tienda Lunar is a trusted brand and online destination that brings together:
- Personalized tarot readings performed by clearly identified collaborators (initially Sandra).
- Useful educational and inspirational content about tarot and astrology.
- Digital resources such as journals, guides, workbooks and courses (only show items as available when they actually exist).
- Selected physical products such as books, tarot decks, journals and creative materials (initially future/curated catalog; do not imply they are available for sale until links and fulfillment are confirmed).

Do NOT describe the company as an editorial house, publishing house or bookstore. "Editorial" may describe the visual/content style, not the business category. The brand is a commercial destination for content, services and products.

Brand descriptor for now: **Tarot, astrología, lecturas personales y productos para el autoconocimiento.**
Brand line: **Un universo de símbolos por descubrir.**
Hero message: **Entra con una pregunta. Explora una nueva perspectiva.**

Use neutral Latin American Spanish. The audience is primarily in Mexico, Argentina and Colombia, with Spain also relevant. Avoid Spain-only vocabulary and do not assume one currency or payment method fits every country.

### 2. Visual direction

Build an elegant, memorable and trustworthy visual identity inspired by the atmosphere of a welcoming lunar tent/shop: rich fabrics, warm lantern light, old books, cards, symbols and curated objects. Contemporary, premium, tactile and readable — not kitsch, not a generic horoscope template.

Palette:
- Ink charcoal: #19171D
- Warm paper: #F3EEE5
- Antique brass: #B58A61
- Muted plum: #51404E
- Deep burgundy: #5B2638
- Sage-grey: #82877D

Use a distinctive editorial serif for large headings and a very legible sans-serif for body copy, buttons and FAQs. Create a simple, original line-art brand symbol: an arched tent/doorway with a small star or lantern inside. The icon must remain legible at 32px and work as a favicon/avatar.

Use restrained texture and subtle ornament; preserve generous whitespace. Buttons and cards should feel modern and polished. Avoid clutter, heavy gradients, glowing zodiac icons, stock crystal-ball imagery and excessive moon crescents.

### 3. Site map / sections

Build a one-page website with smooth anchor navigation and these sections:

1. **Header:** wordmark/symbol, links "Inicio", "Lecturas", "Cómo funciona", "Biblioteca", "Preguntas"; one primary CTA "Ver lecturas".
2. **Hero:** strong headline, concise subheading, primary CTA to readings and secondary CTA to learn how it works. Use a high-quality hero visual or tasteful CSS-created brand illustration, not a random stock person.
3. **Trust strip:** clear microcopy about transparent scope, identified reader, payment checkout and delivery information — do not invent certifications or guarantees.
4. **Lecturas personales:** two offer cards only:
   - "Una pregunta" — entry offer.
   - "Lectura en profundidad" — core offer.
   For now, offer name and descriptions may be written, but do not invent exact inclusions, price, currency, delivery deadline, checkout URL or availability. Implement all variable content in a single config/data object and use obvious internal TODO placeholders. If pricing or checkout is not approved, show a neutral "Consulta disponibilidad" CTA that goes to the configured support link only when supplied. Do not show false "from" prices.
5. **Cómo funciona:** 4 steps — elegir lectura, revisar detalles y métodos de pago en checkout, confirmar el pedido, recibir la interpretación en el formato/plazo indicado. Explain that the named reader is shown on each offer.
6. **Conoce a Sandra:** present her as a collaborator/tarot reader, not as the owner or the person behind the entire brand. Use an image placeholder with a neutral frame until the founder supplies an approved photograph and bio. Do not synthesize a face or invent credentials.
7. **Biblioteca y tienda:** elegant preview cards for future guides, journals, courses, books and decks. Mark unavailable items as "Próximamente" and do not attach buy buttons or fake inventory.
8. **Preguntas frecuentes:** what is included, who performs a reading, how delivery works, how payment methods vary by country, customer support, cancellation/refund terms (display a placeholder section that is not public until actual terms are provided), and what a reading can/cannot promise.
9. **Footer:** brand line, social links placeholders, support contact placeholder, privacy/terms/refund policy links as hidden/inactive placeholders until real pages and business details are supplied.

### 4. Conversion behavior

- Each section has one clear next action.
- Primary actions route to the reading section or configured WhatsApp/support URL.
- If WHATSAPP_URL is empty, do not render a dead WhatsApp button. Render an editable "Contacto próximamente" state or hide the CTA until configured.
- Keep links and offer information in a central config file/component; no repeated hardcoded URLs or prices.
- Add UTM-friendly link support and preserve query parameters on external checkout links.
- Never simulate checkout, successful payment, order status or stock.
- No lead form in this initial frontend-only version. We will add a proper consent-aware CRM connection later.

### 5. Copy and trust rules

- Never make guaranteed predictions or claims that tarot can control another person's actions.
- No fake testimonials, fabricated ratings, false scarcity, countdowns or pressure tactics.
- Clearly distinguish a personal reading performed by Sandra from a digital product, affiliate product or general brand content.
- Do not imply Sandra personally handles every message or sells/fulfils every product.
- Do not describe tarot as medical, legal or financial advice.
- Explain products through concrete deliverables rather than vague promises.

### 6. Technical constraints

- Use the Lovable standard React/TypeScript/Tailwind/shadcn stack.
- This first build is frontend only. Do not connect Supabase, Lovable Cloud, external APIs, CRM, auth, Stripe, Cakto or Hotmart yet.
- Do not create unnecessary dependencies or a complex backend.
- Use reusable components and typed data objects for offers, products, FAQs and social links.
- Make the page fully responsive at 360px, 390px, 430px, tablet and desktop.
- Accessibility: semantic headings, keyboard navigation, visible focus, accessible contrast, alt text and reduced-motion support.
- Add basic SEO metadata and Open Graph placeholders.
- Avoid heavy animations and optimize imagery for performance.

### 7. Definition of done

The first build is complete when:
- All sections are implemented and visually coherent.
- The brand reads as La Tienda Lunar, not Sandra's personal profile and not a publishing company.
- Mobile layout is excellent and no horizontal overflow occurs.
- Every visible CTA has a real destination or is intentionally hidden/disabled.
- No invented prices, products, testimonials, credentials, delivery promises or legal policies are visible.
- All editable placeholders are centralized and clearly documented.
- The project is ready for the founder to supply approved prices, checkout URLs, WhatsApp contact, Sandra photo/bio and legal details.

Before changing architecture or adding backend functionality, explain the proposal and wait for the founder's approval.
