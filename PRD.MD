app_name: LogisticsCo Landing Page (DE)
version: 1.0
owner: <your-company-name>
status: draft

summary:
  purpose: >-
    Create a high-converting, trustworthy landing page for a German logistics
    company that showcases core services and drives quote requests via email.
  primary_goals:
    - Showcase services clearly for B2B buyers
    - Drive quote requests (email-based)
    - Establish trust with certifications, client logos, and proof points
  non_goals:
    - No live shipment tracking
    - No customer portal or account creation
    - No on-page success/thank-you state after submission

audience:
  primary_personas:
    - name: Operations/Logistics Manager
      needs:
        - Reliable transport options
        - Fast quote turnaround
        - Visibility on coverage and capacity
    - name: Procurement Manager
      needs:
        - Clear pricing inputs
        - Compliance & certifications
        - Vendor credibility and references
    - name: E‑commerce Fulfillment Lead
      needs:
        - Parcel/pallet mix capabilities
        - Cut-off times and SLAs
        - Returns handling

platforms:
  - responsive_web (desktop, tablet, mobile)
  locale:
    default: de
    secondary: en
    approach: Copy available in DE first; EN as optional toggle in header.

success_metrics:
  - Quote CTA click-through rate (primary)
  - Completed email handoff rate (mailto triggered)
  - Time on page and scroll depth to Services/Quote module
  - Bounce rate < 45% (desktop target)

brand_and_tone:
  attributes:
    - dependable
    - efficient
    - precise
    - no-nonsense


impressum_and_legal:
  required_links:
    - Impressum
    - Datenschutz
  consent:
    show_consent_checkbox: false   # per request
    notes: "No on-page consent checkbox. Maintain privacy link in footer."

sitemap:
  - path: "/"  # landing page
  - path: "/impressum"
  - path: "/datenschutz"

navigation:
  header:
    items:
      - label: Leistungen
        href: "#services"
      - label: Branchen
        href: "#industries"
      - label: Abdeckung
        href: "#coverage"
      - label: Über uns
        href: "#about"
      - label: FAQ
        href: "#faq"
    primary_cta:
      label_de: Angebot anfordern
      label_en: Request a Quote
      target: "#quote"
  footer:
    columns:
      - title: Unternehmen
        links: ["#about", "#coverage", "#services"]
      - title: Rechtliches
        links: ["/impressum", "/datenschutz"]
      - title: Kontakt
        links:
          - tel: "+49 <Vorwahl> <Nummer>"
          - email: "quotes@yourdomain.de"  # placeholder
          - address: "<Straße> <Hausnummer>, <PLZ> <Stadt>"

page_structure:
  sections:
    - id: hero
      purpose: "Instantly state value proposition and drive to quote."
      content:
        headline_de: "Zuverlässige Logistik in ganz Europa – schnell, sicher, planbar."
        subheadline_de: "Straße · Luft · See · Lager – maßgeschneiderte Lösungen für Ihr Unternehmen."
        primary_cta: { label_de: "Angebot anfordern", href: "#quote" }
        secondary_cta: { label_de: "Direkt anrufen", href: "tel:+49<Nummer>" }
        visuals: "Full‑bleed hero image of modern truck on EU corridor; subtle motion line graphic."
        trust_badges: ["ISO 9001", "TAPA (falls zutreffend)", "AEO (falls zutreffend)"]

    - id: trust_bar
      purpose: "Build credibility early."
      content:
        client_logos: ["Kundenlogo 1", "Kundenlogo 2", "Kundenlogo 3", "Kundenlogo 4"]
        stats: [
          { label: "pünktliche Zustellungen", value: "98%" },
          { label: "Sendungen/Jahr", value: "250k+" },
          { label: "Europaweite Standorte", value: "12" }
        ]
        note: "Replace with verifiable figures only."

    - id: services
      anchor: "#services"
      purpose: "Show breadth of capabilities with concise, outcome-focused copy."
      layout: "Cards with icons; each links to Quote module with preselected service."
      items:
        - name: "Straßentransport (FTL/LTL)"
          bullets: ["Deutschland & EU", "Express & Same‑Day", "ADR (falls zutreffend)"]
        - name: "Luftfracht"
          bullets: ["Schnell & priorisiert", "Door‑to‑Door", "Zollabwicklung"]
        - name: "Seefracht"
          bullets: ["FCL/LCL", "Hafen‑zu‑Hafen & Door‑to‑Door", "Dokumentation"]
        - name: "Lager & Fulfillment"
          bullets: ["Kommissionierung & Verpackung", "Cross‑Docking", "Retouren"]
        - name: "Zoll & Compliance"
          bullets: ["AEO‑Prozesse", "Ein-/Ausfuhr", "Dokumentenprüfung"]

    - id: how_it_works
      purpose: "Reduce friction by making the process tangible."
      steps:
        - title: "Anfrage senden"
          desc: "Senden Sie Ihre Sendungsdaten in 1 Minute."
        - title: "Schnelles Angebot"
          desc: "Wir melden uns mit einem maßgeschneiderten Angebot."
        - title: "Abholung & Transport"
          desc: "Zuverlässige Abholung, transparente Kommunikation."
        - title: "Zustellung"
          desc: "Termingerechte Lieferung und Feedback."

    - id: industries
      anchor: "#industries"
      purpose: "Signal fit by vertical."
      items:
        - name: "E‑Commerce"
          needs: ["Schnittstellen zu Fulfillment", "Retourenmanagement"]
        - name: "Automotive"
          needs: ["Just‑in‑Time/Just‑in‑Sequence", "Sequenzgenauigkeit"]
        - name: "Industrie & Maschinenbau"
          needs: ["Schwergut & Sondermaße", "Termintransporte"]
        - name: "Pharma/Life Sciences (falls zutreffend)"
          needs: ["Temperaturgeführt", "GDP‑Konform"]

    - id: coverage
      anchor: "#coverage"
      purpose: "Show geographic footprint and key lanes."
      content:
        description: "Deutschlandweit + EU; Schwerpunkt DACH, Benelux, Polen, Norditalien."
        map: "Static EU map with highlighted corridors and hubs."
        hubs: ["Berlin", "Hamburg", "München", "Köln", "Leipzig"]

    - id: fleet
      purpose: "Set expectations on capacity & equipment."
      items:
        - type: "Sattelzug / 13,6 m"
          details: ["33 Europaletten", "bis 24 t", "Seit/Heck/Oben Beladung"]
        - type: "Koffer/Box Van"
          details: ["Stadtzustellung", "Sicherheitsausstattung"]
        - type: "Sprinter/3,5 t"
          details: ["Express & Same‑Day", "2–4 Paletten"]

    - id: testimonials
      purpose: "Social proof."
      items:
        - quote: "Seit 3 Jahren zuverlässig – pünktlich und flexibel."
          author: "Leiter Logistik, Mittelstand"
        - quote: "Angebote in wenigen Stunden und faire Preise."
          author: "Head of Procurement, E‑Commerce"

    - id: certifications
      purpose: "De‑risk vendor selection."
      items: ["ISO 9001", "AEO", "TAPA", "GDP (falls zutreffend)"]

    - id: faq
      anchor: "#faq"
      items:
        - q: "Wie schnell erhalte ich ein Angebot?"
          a: "In der Regel innerhalb weniger Stunden an Werktagen."
        - q: "Welche Informationen benötigen Sie?"
          a: "Abhol‑ & Zustellort, Maße/Gewicht, Ware, Timing, besondere Anforderungen."
        - q: "Transportieren Sie Gefahrgut?"
          a: "Auf Anfrage und gemäß ADR‑Vorschriften."

    - id: about
      anchor: "#about"
      purpose: "Short credibility story."
      content:
        founding_year: "<Jahr>"
        employees: "<Anzahl>"
        usp_points: ["Eigener Fuhrpark + Partnernetzwerk", "Schnelle Reaktionszeiten", "Europaweite Abdeckung"]

    - id: quote
      anchor: "#quote"
      purpose: "Primary conversion module to kick off email-based quote."
      method: "Email handoff (no on-page success message)."
      email:
        send_to: "quotes@yourdomain.de"  # placeholder; replace with operational inbox
        subject_template_de: "Angebotsanfrage – {service_type} – {company_name}"
        body_template_de: |
          Firma: {company_name}
          Ansprechpartner: {contact_name}
          E‑Mail: {email}
          Telefon: {phone}
          Service: {service_type}
          Abholung: {pickup_postcode}, {pickup_city}, {pickup_country}
          Zustellung: {dropoff_postcode}, {dropoff_city}, {dropoff_country}
          Ware: {cargo_description}
          Maße (L×B×H cm): {length}×{width}×{height}
          Gewicht (kg): {weight}
          Paletten: {pallets}
          Zeitfenster: {timing}
          Wiederkehrend: {recurring}
          Besondere Anforderungen: {special_requirements}
        handoff:
          type: mailto
          behavior: "Opens user's email client with prefilled subject/body; user sends email manually."
          fallback_if_blocked: "Show inline instructions to copy email address and details."
      fields:
        - id: service_type
          label_de: "Leistung"
          type: select
          required: true
          options: ["Straße (FTL)", "Straße (LTL)", "Luftfracht", "Seefracht", "Lager/FF", "Zoll"]
        - id: company_name
          label_de: "Firma"
          type: text
          required: true
        - id: contact_name
          label_de: "Ansprechpartner"
          type: text
          required: true
        - id: email
          label_de: "E‑Mail"
          type: email
          required: true
        - id: phone
          label_de: "Telefon"
          type: tel
          required: true
        - id: pickup_postcode
          label_de: "PLZ Abholung"
          type: text
          required: true
        - id: pickup_city
          label_de: "Ort Abholung"
          type: text
          required: true
        - id: pickup_country
          label_de: "Land Abholung"
          type: text
          required: true
        - id: dropoff_postcode
          label_de: "PLZ Zustellung"
          type: text
          required: true
        - id: dropoff_city
          label_de: "Ort Zustellung"
          type: text
          required: true
        - id: dropoff_country
          label_de: "Land Zustellung"
          type: text
          required: true
        - id: cargo_description
          label_de: "Ware/Beschreibung"
          type: textarea
          required: true
        - id: length
          label_de: "Länge (cm)"
          type: number
          required: true
        - id: width
          label_de: "Breite (cm)"
          type: number
          required: true
        - id: height
          label_de: "Höhe (cm)"
          type: number
          required: true
        - id: weight
          label_de: "Gewicht (kg)"
          type: number
          required: true
        - id: pallets
          label_de: "Paletten (Anzahl)"
          type: number
          required: false
        - id: timing
          label_de: "Zeitfenster"
          type: select
          required: true
          options: ["sofort", "diese Woche", "dieser Monat", "flexibel"]
        - id: recurring
          label_de: "Wiederkehrend"
          type: select
          options: ["ja", "nein"]
          required: true
        - id: special_requirements
          label_de: "Besondere Anforderungen"
          type: textarea
          placeholder_de: "z. B. ADR, Temperatur, Hebebühne, Avis, Terminlieferung"
          required: false
      cta:
        label_de: "Angebot anfordern"
        behavior: "Prefill email and open mail client; no on-page success message."
      compliance_note: "No consent checkbox per request; keep Datenschutz link accessible."

copy_guidelines:
  style: "Short, concrete sentences. Avoid jargon; translate technical terms where needed."
  voice: "Confident, service-oriented, specific on outcomes and SLAs."
  examples:
    hero_headline_de: "Zuverlässige Logistik in ganz Europa – schnell, sicher, planbar."
    hero_sub_de: "Straße · Luft · See · Lager – maßgeschneiderte Lösungen für Ihr Unternehmen."
    cta_de: "Angebot anfordern"

seo:
  page_title_de: "Logistik in Deutschland & EU – FTL/LTL, Luft, See, Lager | <Firma>"
  meta_description_de: >-
    <Firma> bietet zuverlässige Transport- und Logistiklösungen: FTL/LTL,
    Luft- & Seefracht, Lager & Fulfillment. Jetzt Angebot anfordern.
  keywords_de: ["Logistik Deutschland", "Transport Europa", "FTL", "LTL", "Luftfracht", "Seefracht", "Lager", "Zoll"]
  open_graph:
    title: "<Firma> – Zuverlässige Logistik in Deutschland & EU"
    description: "Schnelle Angebote. Europaweite Abdeckung."
    image_alt: "Moderner LKW auf Autobahn in Europa"

accessibility_requirements:
  - Color contrast WCAG AA for text/buttons
  - Focus states visible on interactive elements
  - All images have descriptive alt text (DE)
  - Form labels tied to inputs; errors described in text
  - Keyboard navigation supported

performance_requirements:
  - Optimized images (responsive sizes)
  - Defer non-critical scripts
  - Minimize layout shift; reserve media space

tracking_and_analytics:
  events:
    - name: nav_quote_click
      when: "Header CTA clicked"
    - name: hero_quote_click
      when: "Hero CTA clicked"
    - name: quote_form_opened
      when: "User interacts with Quote section"
    - name: mailto_initiated
      when: "Mail client opened (mailto link clicked)"

content_assets_needed:
  - 6–8 client logos (SVG/PNG)
  - Hero image (1920×1080), mobile crop (1080×1350)
  - Map graphic with EU corridors
  - Certification badges
  - 2–3 testimonial quotes with names/titles

acceptance_criteria:
  - Landing page renders correctly on Chrome, Firefox, Safari, Edge (latest), iOS/Android
  - Primary CTA visible without scrolling on desktop and mobile
  - Services section reachable within first screen scroll
  - Quote module functional; clicking CTA opens prefilled email in default client
  - Impressum & Datenschutz links present and working
  - No success/thank-you state displayed after email handoff

open_questions:
  - Provide operational inbox for quotes (replace placeholder email)
  - Confirm which certifications are applicable (ISO/TAPA/AEO/GDP)
  - Verify real stats (on-time %, shipments/year, locations)
  - Decide on English copy now or later (toggle present)
