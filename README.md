# opeyemi_taofeek75
i want to create a portfolio 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Opeyemi Taofeek Abdulmumeen | Portfolio</title>
  <meta name="description" content="Agricultural & Bio-Resources Engineer from Nigeria. Maintenance planning, post-harvest processing, research, Python/ML, and STEM leadership." />
  <style>
    :root {
      --bg: #f6f8f7;
      --surface: #ffffff;
      --surface-alt: #eef3f0;
      --text: #16201b;
      --muted: #4e6158;
      --accent: #1b5e43;
      --accent-soft: #e3f0ea;
      --border: #dce5e0;
      --max-w: 1020px;
      --radius: 14px;
      --shadow: 0 8px 24px rgba(22, 32, 27, 0.06);
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.65;
    }

    a { color: var(--accent); text-decoration: none; }
    a:hover { text-decoration: underline; }

    header {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(246, 248, 247, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav-wrap {
      max-width: var(--max-w);
      margin: 0 auto;
      padding: 0.9rem 1.25rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .brand {
      font-weight: 700;
      font-size: 0.98rem;
      color: var(--text);
      letter-spacing: -0.01em;
    }

    nav {
      display: flex;
      gap: 1.1rem;
      flex-wrap: wrap;
      font-size: 0.92rem;
    }

    nav a { color: var(--muted); font-weight: 500; }
    nav a:hover { color: var(--accent); text-decoration: none; }

    .menu-btn {
      display: none;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.4rem 0.7rem;
      font-size: 0.9rem;
      color: var(--text);
      cursor: pointer;
    }

    main {
      max-width: var(--max-w);
      margin: 0 auto;
      padding: 2.25rem 1.25rem 4rem;
    }

    .hero {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 2rem;
      box-shadow: var(--shadow);
      display: grid;
      grid-template-columns: 156px 1fr;
      gap: 1.75rem;
      align-items: center;
    }

    .avatar {
      width: 156px;
      height: 192px;
      object-fit: cover;
      object-position: top center;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: var(--surface-alt);
    }

    .eyebrow {
      display: inline-block;
      background: var(--accent-soft);
      color: var(--accent);
      font-size: 0.82rem;
      font-weight: 600;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      margin-bottom: 0.65rem;
    }

    h1 {
      margin: 0 0 0.35rem;
      font-size: clamp(1.65rem, 3.2vw, 2.3rem);
      line-height: 1.2;
      letter-spacing: -0.02em;
    }

    .subtitle {
      margin: 0 0 0.75rem;
      color: var(--muted);
      font-size: 1.03rem;
    }

    .meta-line {
      margin: 0 0 1.25rem;
      font-size: 0.9rem;
      color: var(--muted);
    }

    .btn-row {
      display: flex;
      gap: 0.75rem;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      padding: 0.62rem 1.05rem;
      border-radius: 9px;
      font-weight: 600;
      font-size: 0.92rem;
      border: 1px solid var(--accent);
      transition: transform 0.12s ease, background 0.12s ease;
    }

    .btn:hover { text-decoration: none; transform: translateY(-1px); }
    .btn-primary { background: var(--accent); color: #fff; }
    .btn-ghost { background: transparent; color: var(--accent); }

    section { margin-top: 2.5rem; }

    .section-title {
      margin: 0 0 1rem;
      font-size: 1.35rem;
      letter-spacing: -0.015em;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .section-title::after {
      content: "";
      flex: 1;
      height: 1px;
      background: var(--border);
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1.45rem 1.6rem;
      box-shadow: var(--shadow);
    }

    .stack { display: grid; gap: 1rem; }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 1rem;
    }

    .item-head {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 0.35rem;
    }

    .item-title { font-weight: 700; font-size: 1.05rem; margin: 0; }
    .item-meta { color: var(--accent); font-weight: 600; font-size: 0.9rem; }
    .item-sub { color: var(--muted); font-size: 0.92rem; margin: 0 0 0.55rem; }

    ul.clean {
      margin: 0.45rem 0 0;
      padding-left: 1.15rem;
      color: var(--text);
    }

    ul.clean li { margin-bottom: 0.3rem; }

    .coursework {
      margin-top: 0.9rem;
      padding-top: 0.85rem;
      border-top: 1px solid var(--border);
      font-size: 0.92rem;
      color: var(--muted);
    }

    .chips {
      display: flex;
      flex-wrap: wrap;
      gap: 0.55rem;
    }

    .chip {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 0.4rem 0.78rem;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 500;
    }

    .cert-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 0.9rem;
    }

    .cert-org { font-size: 0.85rem; font-weight: 700; color: var(--accent); text-transform: uppercase; letter-spacing: 0.03em; }
    .cert-name { margin: 0.2rem 0; font-weight: 600; }
    .cert-date { margin: 0; font-size: 0.88rem; color: var(--muted); }

    .contact-links {
      display: flex;
      flex-wrap: wrap;
      gap: 0.7rem;
      margin-top: 1rem;
    }

    .pill-link {
      display: inline-block;
      padding: 0.5rem 0.95rem;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--surface-alt);
      color: var(--text);
      font-weight: 600;
      font-size: 0.9rem;
    }

    .pill-link:hover {
      border-color: var(--accent);
      color: var(--accent);
      text-decoration: none;
    }

    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.88rem;
      padding: 1.5rem 1rem 2.5rem;
    }

    @media (max-width: 700px) {
      .hero { grid-template-columns: 1fr; text-align: center; }
      .avatar { margin: 0 auto; }
      .btn-row, .contact-links { justify-content: center; }
      .menu-btn { display: inline-block; }
      nav {
        display: none;
        position: absolute;
        top: 100%;
        left: 0;
        right: 0;
        background: var(--surface);
        border-bottom: 1px solid var(--border);
        padding: 1rem 1.25rem;
        flex-direction: column;
        gap: 0.75rem;
      }
      nav.open { display: flex; }
    }
  </style>
</head>
<body>
  <header>
    <div class="nav-wrap">
      <a class="brand" href="#">Opeyemi T. Abdulmumeen</a>
      <button class="menu-btn" id="menuBtn" aria-expanded="false" aria-controls="navMenu">Menu</button>
      <nav id="navMenu">
        <a href="#about">About</a>
        <a href="#experience">Experience</a>
        <a href="#projects">Projects</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#certifications">Certifications</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" aria-label="Introduction">
      <img class="avatar" src="assets/profile.jpg" alt="Portrait of Opeyemi Taofeek Abdulmumeen" />
      <div>
        <span class="eyebrow">Ogun &amp; Zaria, Nigeria</span>
        <h1>Opeyemi Taofeek Abdulmumeen</h1>
        <p class="subtitle">Agricultural &amp; Bio-Resources Engineer &middot; Maintenance Planning &middot; STEM Tutor</p>
        <p class="meta-line">B.Eng. (Second Class Upper, 4.38/5.0, ABU Zaria) &middot; opyemitaofeek75@gmail.com &middot; (+234) 815 574 8822</p>
        <div class="btn-row">
          <a class="btn btn-primary" href="#contact">Get in touch</a>
          <a class="btn btn-ghost" href="assets/resume.pdf" target="_blank" rel="noopener">Resume (PDF)</a>
          <a class="btn btn-ghost" href="https://www.linkedin.com/in/opeyemi-abdulmumeen" target="_blank" rel="noopener">LinkedIn</a>
        </div>
      </div>
    </section>

    <section id="about">
      <h2 class="section-title">About</h2>
      <div class="card">
        <p style="margin: 0;">
          Agricultural and Bio-Resources Engineering graduate bridging agronomy, post-harvest engineering,
          and industrial operations, backed by four years of leadership and mentoring. Skilled in drying
          evaluation, R&amp;D documentation, maintenance planning, and root-cause diagnostics to reduce waste
          and strengthen food value chains. Actively building Python, data science, and machine learning
          capabilities while pursuing postgraduate opportunities.
        </p>
      </div>
    </section>

    <section id="experience">
      <h2 class="section-title">Experience</h2>
      <div class="stack">
        <article class="card">
          <div class="item-head">
            <h3 class="item-title">Engineering Assistant (Maintenance Planner) &mdash; NYSC</h3>
            <span class="item-meta">May 2026 &ndash; Sep 2026</span>
          </div>
          <p class="item-sub">Nestl&eacute; Nigeria PLC &middot; Ogun, Nigeria</p>
          <ul class="clean">
            <li>Facilitated weekly and monthly maintenance planning, kitting, and resource allocation for mechanical and electrical teams of 50+ technicians aligned with PM frequencies, failure trends, and OEM guidance.</li>
            <li>Analyzed spare part movement using Microsoft Excel, SAP, PROMETHEUS, and CMMS workflows to reduce critical stock-outs.</li>
            <li>Tutored 20 Nestl&eacute; technical training students on engineering planning and scheduling.</li>
          </ul>
        </article>

        <article class="card">
          <div class="item-head">
            <h3 class="item-title">Engineering Industrial Trainee</h3>
            <span class="item-meta">Jun 2023 &ndash; Nov 2023</span>
          </div>
          <p class="item-sub">Premier Seed Nigeria Ltd &middot; Kaduna, Nigeria</p>
          <ul class="clean">
            <li>Supported seed processing unit operations (threshing, cleaning, grading, sieving, destoning, chemical mixing/application, and packaging) and quality control.</li>
            <li>Managed operational workflows, field inspection, data cleaning/analysis, and research documentation across a 5+ hectare seed cultivation facility, including Quality Protein Maize (QPM) activities.</li>
          </ul>
        </article>

        <article class="card">
          <div class="item-head">
            <h3 class="item-title">STEM Tutor &amp; Student Leadership</h3>
            <span class="item-meta">2018 &ndash; 2024</span>
          </div>
          <p class="item-sub">Ahmadu Bello University &amp; Secondary Outreach</p>
          <ul class="clean">
            <li><strong>NIAE-SB ABU Chapter President (2023&ndash;2024) &amp; Vice President (2022&ndash;2023):</strong> Managed a 0.75-hectare soybean farming project, secured 100+ classroom seats via fundraising, led STEM outreach, and organized technical workshops.</li>
            <li><strong>Executive &amp; Tutoring Roles:</strong> Assistant General Secretary (ABRESA, 2020&ndash;2021) and PRO (NAOS, 2018&ndash;2019); mentored peers and coached high school students in physics, mathematics, and JAMB preparation.</li>
          </ul>
        </article>
      </div>
    </section>

    <section id="projects">
      <h2 class="section-title">Projects &amp; Research</h2>
      <div class="grid-2">
        <article class="card">
          <div class="item-head">
            <h3 class="item-title">Modified Charcoal-Powered Kilishi Dryer</h3>
            <span class="item-meta">Team Lead</span>
          </div>
          <p class="item-sub">Final Year B.Eng. Research Project &middot; ABU Zaria</p>
          <p style="margin: 0;">
            Ran two-stage thermal experiments under controlled airflow (1&ndash;3 m/s) over 7 hours, logging
            moisture loss and relative humidity every 30 minutes. Replaced open sun drying with a hygienic
            enclosure, cutting drying time by 70&ndash;90% with uniform moisture and higher thermal efficiency.
          </p>
        </article>

        <article class="card">
          <div class="item-head">
            <h3 class="item-title">Spare Parts &amp; Maintenance Planning Analytics</h3>
            <span class="item-meta">Operations</span>
          </div>
          <p class="item-sub">Excel &middot; SAP &middot; PROMETHEUS &middot; CMMS</p>
          <p style="margin: 0;">
            Structured PM kitting schedules, failure-trend reviews, and stock movement analyses to support
            50+ technicians and minimize unplanned downtime.
          </p>
        </article>

        <article class="card">
          <div class="item-head">
            <h3 class="item-title">Seed Processing &amp; QPM R&amp;D Documentation</h3>
            <span class="item-meta">Agronomy</span>
          </div>
          <p class="item-sub">Field Inspection &middot; Data Cleaning &middot; QA</p>
          <p style="margin: 0;">
            Tracked multi-hectare seed cultivation and post-harvest conditioning workflows, translating
            field observations into organized datasets for review.
          </p>
        </article>

        <article class="card">
          <div class="item-head">
            <h3 class="item-title">0.75-Hectare Soybean Cultivation &amp; Outreach</h3>
            <span class="item-meta">Leadership</span>
          </div>
          <p class="item-sub">NIAE-SB ABU Chapter</p>
          <p style="margin: 0;">
            Oversaw land preparation through harvest alongside student fundraising and secondary-school
            STEM sensitization campaigns.
          </p>
        </article>
      </div>
    </section>

    <section id="education">
      <h2 class="section-title">Education &amp; Volunteering</h2>
      <div class="stack">
        <article class="card">
          <div class="item-head">
            <h3 class="item-title">B.Eng. Agricultural and Bio-Resources Engineering</h3>
            <span class="item-meta">2017 &ndash; 2024</span>
          </div>
          <p class="item-sub">Ahmadu Bello University, Kaduna &middot; CGPA: 4.38 / 5.0 (Second Class Upper, EQF 6)</p>
          <div class="coursework">
            <strong>Relevant coursework:</strong> Calculus, Differential Equations, Fluid Mechanics,
            Thermodynamics, Dynamics, Circuit Theory, Soil &amp; Water Conservation, Farm Structures,
            Processing &amp; Storage, Machine Design, Strength of Materials, Engineering Graphics, Food
            Engineering, Agricultural Power &amp; Machinery.
          </div>
        </article>

        <article class="card">
          <div class="item-head">
            <h3 class="item-title">Volunteering &amp; Affiliations</h3>
            <span class="item-meta">2024 &ndash; 2026</span>
          </div>
          <ul class="clean">
            <li><strong>NYSC CDS Member (2025&ndash;2026):</strong> Community flood/pollution prevention and school hygiene education.</li>
            <li><strong>Nestl&eacute; Sustainability Squad Volunteer (Jun 2026):</strong> World Environment Day clean-up and awareness initiative.</li>
            <li><strong>Memberships:</strong> IAENG Member (2026), NSE Graduate Member (2025&ndash;Present), NIAE Student Member (2024).</li>
          </ul>
        </article>
      </div>
    </section>

    <section id="skills">
      <h2 class="section-title">Skills</h2>
      <div class="card">
        <div class="chips">
          <span class="chip">Python (Pandas, NumPy, Matplotlib, scikit-learn)</span>
          <span class="chip">SPSS</span>
          <span class="chip">Microsoft Excel</span>
          <span class="chip">SAP</span>
          <span class="chip">PROMETHEUS</span>
          <span class="chip">CMMS</span>
          <span class="chip">Heat &amp; Mass Transfer</span>
          <span class="chip">Drying Kinetics &amp; Process Modelling</span>
          <span class="chip">Maintenance Planning</span>
          <span class="chip">Precision Agriculture &amp; GIS/Drone</span>
          <span class="chip">AI / Machine Learning</span>
          <span class="chip">Technical Mentoring</span>
        </div>
      </div>
    </section>

    <section id="certifications">
      <h2 class="section-title">Certifications</h2>
      <div class="cert-list">
        <div class="card">
          <div class="cert-org">Precision Field Academy</div>
          <p class="cert-name">Digital Technology for Precision Agriculture</p>
          <p class="cert-date">September 2026</p>
        </div>
        <div class="card">
          <div class="cert-org">DroneDeploy</div>
          <p class="cert-name">Agricultural Analyst</p>
          <p class="cert-date">September 2026</p>
        </div>
        <div class="card">
          <div class="cert-org">NYSC</div>
          <p class="cert-name">Certificate of National Service</p>
          <p class="cert-date">September 2026</p>
        </div>
        <div class="card">
          <div class="cert-org">TS Academy</div>
          <p class="cert-name">Certificate of Completion in Data Science</p>
          <p class="cert-date">July 2026</p>
        </div>
        <div class="card">
          <div class="cert-org">TechCrush</div>
          <p class="cert-name">AI and Machine Learning (ACTD Accredited)</p>
          <p class="cert-date">June 2026</p>
        </div>
        <div class="card">
          <div class="cert-org">FAO e-Learning Academy</div>
          <p class="cert-name">Introduction to Agriculture Ecosystem-based Solutions</p>
          <p class="cert-date">September 2025</p>
        </div>
      </div>
    </section>

    <section id="contact">
      <h2 class="section-title">Contact</h2>
      <div class="card">
        <p style="margin: 0;">
          Palm View Estate, Siun, Ogun State, Nigeria &middot; Open to engineering, operations, and postgraduate opportunities.
        </p>
        <div class="contact-links">
          <a class="pill-link" href="mailto:opyemitaofeek75@gmail.com">Email</a>
          <a class="pill-link" href="tel:+2348155748822">Call / WhatsApp</a>
          <a class="pill-link" href="https://www.linkedin.com/in/opeyemi-abdulmumeen" target="_blank" rel="noopener">LinkedIn</a>
          <a class="pill-link" href="assets/resume.pdf" target="_blank" rel="noopener">Resume (PDF)</a>
        </div>
      </div>
    </section>
  </main>

  <footer>
    &copy; <span id="year">2026</span> Opeyemi Taofeek Abdulmumeen
  </footer>

  <script>
    const menuBtn = document.getElementById("menuBtn");
    const navMenu = document.getElementById("navMenu");
    menuBtn.addEventListener("click", () => {
      const isOpen = navMenu.classList.toggle("open");
      menuBtn.setAttribute("aria-expanded", String(isOpen));
    });
    navMenu.querySelectorAll("a").forEach((link) => {
      link.addEventListener("click", () => {
        navMenu.classList.remove("open");
        menuBtn.setAttribute("aria-expanded", "false");
      });
    });
    document.getElementById("year").textContent = String(new Date().getFullYear());
  </script>
</body>
</html><img width="1043" height="960" alt="assetsprofile jpg" src="https://github.com/user-attachments/assets/25fe7b19-d328-477e-88c8-290fc13948bd" />
