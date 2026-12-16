---
# GitHub Pages renders this page at the existing homepage URL.
# Edit the information down to the second --- to update the page.
layout: null
permalink: /
redirect_from:
  - /about/
  - /about.html
title: "Xinhan Zhang"
excerpt: "Xinhan Zhang is an assistant professor at SWUFE in Chengdu whose research focuses on decision theory and information economics."

# Paths beginning with files/ are relative to the homepage.
email: "zhangxh13@outlook.com"
location: "Chengdu, China"
cv: "files/Xinhan_Zhang_CV.pdf"
ies: "https://ies.swufe.edu.cn/ENGLISH.htm"
position: "Assistant Professor"
center: "Center for Intelligence Economic Science (iES)"
university: "Southwestern University of Finance and Economics (SWUFE)"
research: >-
  I work in decision theory and information economics. I study how people choose
  between correlated risks, how they update their beliefs, and how researchers can
  measure those beliefs without influencing choices.
background: >-
  Before joining SWUFE, I was a postdoctoral fellow at IGIER, Bocconi University.
  I hold a PhD in economics from the National University of Singapore. At Tsinghua
  University, I earned a BS in mathematics and physics and a BA in economics.

# A name without an entry here is displayed as plain text.
coauthor_links:
  "Yi-Chun Chen": "https://yichun.articulation.website/"
  "Liaoliang Zhang": "https://liaoliangzhang.github.io/"
  "Soo Hong Chew": "https://scholar.google.com/citations?user=-uCAbWkAAAAJ&hl=en"

# Give each paper a unique id. Omit url and format for a title without a link.
papers:
  - id: pairwise-consistency
    title: "Consistency and Pairwise Consistency"
    coauthors: ["Yi-Chun Chen"]
    abstract: >-
      We study the finite Harsanyi model where each agent’s type is associated with a
      posterior belief over some fundamental uncertainty and type profiles of other
      agents. We show that if the agents’ posteriors have full support, the model admits a
      common prior (i.e., is consistent in Harsanyi’s sense) if and only if any pair of
      agents have a common prior. We extend the result to Aumann models where posteriors
      need not have full support but satisfy a condition called _double irreducibility_
      which strengthens the irreducibility condition of Samet (1998). Our results imply
      circumstances where characterizations of consistency such as the no-trade theorems
      and the convergence of higher-order expectations reduce to the corresponding
      characterizations for pairwise consistency.

  - id: bang-bang
    title: "Bang-Bang Correlation Sensitivity: A Local-to-Global Dichotomy for Correlation Preference"
    coauthors: ["Yi-Chun Chen", "Soo Hong Chew"]
    url: "https://arxiv.org/pdf/2611.05188"
    format: "PDF"
    abstract: >-
      Binary choice under risk can depend on how the alternative outcomes are jointly
      distributed. We show that in a finite outcome space, continuity, completeness, and
      betweenness impose a local-to-global restriction on this dependence: indifference
      between two alternatives with one common marginal distribution, however their
      outcomes are jointly distributed, implies correlation insensitivity for all
      lotteries supported on the same outcomes. In the correlation-sensitive case, these
      three axioms alone characterize correlation weighted utility, which combines
      statewise comparisons with a bilinear function of the marginal lotteries. In the
      correlation-insensitive case, an additional projective independence axiom yields
      Fishburn’s (1982) skew-symmetric bilinear representation. Strong independence
      reduces correlation weighted utility to Lanzani’s (2022) correlation expected
      utility representation. We extend the correlation-sensitive characterization to
      finitely supported lotteries on general metrizable outcome spaces. The resulting
      framework distinguishes correlation effects from departures from classical
      independence, and yields testable restrictions linking choices between identically
      distributed lotteries to correlated Allais behavior.

  - id: cps
    title: "Correlation Probabilistic Sophistication"
    coauthors: ["Yi-Chun Chen", "Soo Hong Chew"]
    url: "https://arxiv.org/pdf/2611.05110"
    format: "PDF"
    abstract: >-
      We study binary choice under uncertainty when the comparison between two acts can
      depend on the joint distribution of their realized outcomes. This motivates
      correlation probabilistic sophistication (CPS), a subjective reduction principle
      that extends both probabilistic sophistication and Fishburn’s nontransitive
      subjective expected utility. We show how simultaneous event exchangeability elicits
      a unique solvable finitely additive subjective probability and reduces binary
      comparisons of acts to induced joint laws. Under convex range, the induced domain
      coincides with the full finite joint-law domain, allowing the transfer of
      correlation-utility representations from risk and, under completeness and Strong
      Independence, correlation expected utility with a skew-symmetric comparison kernel.
      Under completeness and transitivity, CPS collapses to ordinary probabilistic
      sophistication. We further extend the framework to multiple small worlds, allowing
      correlation sensitivity to vary with the source of uncertainty.

  - id: belief-statistics
    title: "How to Ask for Belief Statistics without Distortion?"
    coauthors: ["Yi-Chun Chen", "Ruoyu Wang"]
    url: "https://arxiv.org/pdf/2602.10474"
    format: "PDF"
    abstract: >-
      Belief elicitation is ubiquitous in experiments but can distort behavior in the main
      tasks. We study when, and how, an experimenter can ask for a series of
      action-dependent belief statistics after a subject chooses an action, while
      incentivizing truthful reports without distorting the subject’s optimal action in
      the main experimental tasks. We first propose a novel mechanism called the
      Counterfactual Scoring Rule (CSR), which achieves such nondistortionary elicitation
      of any single belief statistic by decomposing it into supplemental
      action-independent statistics. In contrast, when eliciting a fixed set of belief
      statistics without such decomposition, we show that robust nondistortionary
      elicitation is achievable if and only if the questions satisfy a joint alignment
      condition with the task payoff. The necessity of joint alignment is established
      through a graph theoretical approach, while its sufficiency follows from invoking an
      adaptation of the Becker–DeGroot–Marschak mechanism. Our characterization applies to
      experiments with general task-payoff structures and belief elicitation questions.

  - id: age-discrimination
    title: "Age Discrimination in Hiring: Evidence from Online Job Ads"
    coauthors: ["Qinyue Luo", "Liaoliang Zhang"]
    url: "https://www.rfberlin.com/wp-content/uploads/2025/04/25011_updated.pdf"
    format: "PDF"
    abstract: >-
      We analyze explicit age discrimination in an online job market and job seekers’
      responses to it in China, using nearly 8 million job postings with ad-level group
      characteristics of applicants. In nearly half of job postings, employers explicitly
      state age restrictions and often exclude older applicants. To rationalize this, we
      develop a dynamic game in which older workers incur a disutility from employment at
      a biased firm, while biased employers trade off a larger applicant pool against
      higher screening costs. Consistent with the model’s predictions, empirical results
      show that age restrictions encourage younger workers but discourage middle-aged and
      older workers, although some ineligible candidates still apply to high-wage or
      high-skill positions. Firms are more likely to impose age limits when jobs demand
      high work intensity, low skill levels, or when they face greater hiring costs and
      weaker market competition. Our results highlight that explicit age preferences, by
      altering both the composition of applicants and the costs of screening, can sustain
      discriminatory hiring equilibria even in competitive labor markets.

teaching:
  - level: "PhD"
    courses: ["Behavioral Economics", "Mathematics for Economists"]
  - level: "Undergraduate"
    courses: ["Market and Mechanism Design"]
---
{::nomarkdown}
{% include base_path %}
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ page.title | escape }} | Economics, SWUFE</title>
  <meta name="description" content="{{ page.excerpt | escape }}">
  <link rel="canonical" href="{{ base_path }}/">
  <meta property="og:type" content="profile">
  <meta property="og:title" content="{{ page.title | escape }} | Economics, SWUFE">
  <meta property="og:description" content="{{ page.excerpt | escape }}">
  <meta property="og:url" content="{{ base_path }}/">
  <meta property="og:image" content="{{ base_path }}/images/{{ site.author.avatar | replace: ' ', '%20' }}">
  <style>
    :root {
      --ink: #172a38;
      --text: #273b49;
      --muted: #536571;
      --link: #096664;
      --rule: #dce4e8;
      --serif: Georgia, "Times New Roman", serif;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
      color: var(--text);
      background: white;
    }
    * { box-sizing: border-box; }
    body { width: min(100% - 5rem, 65rem); margin: 0 auto; line-height: 1.6; }
    h1, h2, h3, p, dl, dd { margin: 0; }
    h1, h2 { font-family: var(--serif); font-weight: 500; line-height: 1.15; color: var(--ink); }
    h1 { font-size: clamp(2.15rem, 3.5vw, 2.7rem); letter-spacing: -.035em; }
    h2 { font-size: 1.86rem; letter-spacing: -.025em; }
    a, button, summary { color: var(--link); cursor: pointer; }
    a { text-decoration: none; }
    a:hover, button:hover, summary:hover { text-decoration: underline; text-underline-offset: .23em; }
    :focus-visible { outline: 3px solid var(--link); outline-offset: 4px; border-radius: 2px; }
    :target { scroll-margin-top: 1.5rem; }
    svg { width: 1.15em; height: 1.15em; stroke: currentColor; fill: none; stroke-width: 1.65; stroke-linecap: round; stroke-linejoin: round; flex-shrink: 0; }
    .skip { position: absolute; top: -5rem; background: white; padding: .7em; }
    .skip:focus { top: .5rem; z-index: 2; }
    .mast, nav, .cv, address a, .section-head, footer { display: flex; align-items: center; }
    .mast, .section-head, footer { justify-content: space-between; gap: 1rem; }
    .mast { padding: 2rem 0 1.45rem; border-bottom: 1px solid #bacbce; }
    nav { gap: 2rem; font-size: 1rem; font-weight: 500; }
    nav a { color: var(--ink); padding: .5rem 0; }
    nav a:hover { color: var(--link); }
    .cv { gap: .36rem; color: var(--link); }
    .columns { display: grid; grid-template-columns: 13.75rem minmax(0, 1fr); gap: clamp(2rem, 5.5vw, 4.65rem); align-items: start; padding: 2.4rem 0 3.25rem; }
    aside { position: sticky; top: 2.3rem; align-self: start; }
    .portrait { display: block; width: 11rem; height: auto; border: 1px solid var(--rule); border-radius: .55rem; }
    .position { margin-top: 1.12rem; font-weight: 600; font-size: 1.08rem; color: var(--ink); }
    .location { margin-top: .08rem; color: var(--muted); font-size: .97rem; }
    address { margin-top: .8rem; font-size: .94rem; font-style: normal; }
    address a { min-height: 2rem; gap: .56rem; width: fit-content; }
    address span { overflow-wrap: anywhere; }
    .intro { font-size: 1.07rem; line-height: 1.58; }
    .intro p + p { margin-top: .8rem; }
    .intro a, .byline a { text-decoration: underline; text-decoration-thickness: 1px; text-underline-offset: .19em; text-decoration-color: #70a6a2; }
    .intro a:hover, .byline a:hover { text-decoration-color: currentColor; }
    .section-head { margin-top: 2.05rem; padding-bottom: .68rem; border-bottom: 1px solid #bacbce; flex-wrap: wrap; }
    button, summary { font-family: inherit; font-size: .94rem; font-weight: 500; line-height: 1.4; }
    button { padding: .42rem 0; background: none; border: 0; }
    .paper { position: relative; padding: 1.05rem 0 1rem; border-bottom: 1px solid var(--rule); }
    .paper:last-child { border: 0; }
    .citation { padding-right: 7.4rem; }
    h3 { font: 600 1.235rem/1.32 var(--serif); letter-spacing: -.012em; text-wrap: balance; }
    h3 br { display: none; }
    @media (min-width: 64rem) { h3 br { display: inline; } }
    h3 a:hover { text-decoration: none; }
    h3 a span { text-decoration: underline; text-decoration-thickness: 1px; text-underline-offset: .16em; }
    h3 a:hover span, h3 a:focus-visible span { text-decoration-thickness: 2px; }
    h3 small { font: 500 .78rem/1 sans-serif; display: inline; vertical-align: .12em; letter-spacing: .03em; color: var(--muted); margin-left: .22rem; }
    .byline { margin-top: .27rem; font-size: .97rem; color: var(--muted); line-height: 1.45; }
    .byline a { white-space: nowrap; }
    summary { list-style: none; position: absolute; top: .56rem; right: 0; display: flex; align-items: center; gap: .55rem; min-height: 2.65rem; padding-left: .6rem; }
    summary::-webkit-details-marker { display: none; }
    summary::before, summary::after { content: ""; width: .82rem; height: 1.5px; background: currentColor; }
    summary::after { position: absolute; left: .6rem; transform: rotate(90deg); }
    details[open] summary::after { display: none; }
    .abstract { margin: .95rem 0 .3rem; max-width: 73ch; line-height: 1.65; }
    .abstract p + p { margin-top: .9rem; }
    #teaching .section-head { margin-top: 1.2rem; }
    dl { display: grid; grid-template-columns: max-content 1fr; gap: .52rem 1.7rem; padding-top: 1rem; }
    dt { font-weight: 600; color: var(--ink); }
    footer { border-top: 1px solid var(--rule); color: var(--muted); font-size: .9rem; padding: 1.15rem 0 2rem; }
    @media (max-width: 55rem) {
      body { width: min(100% - 3rem, 44rem); }
      .columns { display: block; padding-top: 1.8rem; }
      aside { display: flex; align-items: center; gap: 1.45rem; position: static; margin-bottom: 1.5rem; }
      .portrait { width: 7.5rem; }
      .position { margin-top: 0; }
      address { margin-top: .42rem; }
    }
    @media (max-width: 39rem) {
      body { width: calc(100% - 2.5rem); }
      .mast { flex-direction: column; align-items: start; gap: .52rem; padding: 1.45rem 0 .48rem; }
      nav { gap: 1.45rem; flex-wrap: wrap; font-size: .98rem; }
      .columns { padding: 1.25rem 0 2rem; }
      h3 { overflow-wrap: anywhere; }
      aside { gap: 1rem; margin-bottom: 1.25rem; }
      .portrait { width: min(28vw, 6.75rem); }
      .identity { min-width: 0; }
      .intro { text-wrap: pretty; }
      .position { font-size: 1rem; }
      address { font-size: .88rem; }
      address a { min-height: 1.9rem; gap: .4rem; }
      h2 { font-size: 1.55rem; }
      .intro { font-size: 1rem; }
      .section-head { gap: .25rem .8rem; margin-top: 1.7rem; padding-bottom: .48rem; }
      button { font-size: .875rem; }
      .citation { padding-right: 0; }
      .paper { padding: .95rem 0 .3rem; }
      h3 { font-size: 1.18rem; }
      .byline { font-size: .94rem; }
      summary { position: relative; top: 0; padding-left: 0; width: fit-content; min-height: 2.7rem; }
      summary::after { left: 0; }
      .abstract { margin: .15rem 0 1rem; }
      dl { display: block; padding-top: .8rem; }
      dd + dt { margin-top: .7rem; }
    }
    @media (max-width: 22.4rem) {
      aside { align-items: center; gap: .72rem; }
      .portrait { width: 25vw; }
      .section-head { align-items: baseline; }
      address a svg { display: none; }
      address a { letter-spacing: -.01em; }
      nav { gap: 0; justify-content: space-between; width: 100%; }
    }
    @media (max-width: 19rem) {
      .portrait { width: 22vw; }
      address a span { overflow-wrap: anywhere; }
    }
    @media print {
      body { width: 100%; }
      .mast { padding: 0 0 .6rem; }
      .columns { display: block; padding: .8rem 0; }
      .portrait, .skip, nav, summary, button, footer, .position, .location, address a + a { display: none; }
      aside { position: static; margin: 0 0 .5rem; }
      address { margin: 0; }
      h2, h3, .citation, .section-head { break-after: avoid; }
      .citation { padding-right: 0; }
      p { widows: 3; orphans: 3; }
    }

  </style>
</head>
<body id="top">
  <a class="skip" href="#main">Skip to content</a>
  <header class="mast">
    <h1>{{ page.title | escape }}</h1>
    <nav aria-label="Primary">
      <a href="#working-papers">Working papers</a>
      <a href="#teaching">Teaching</a>
      <a class="cv" href="{{ page.cv | escape }}" aria-label="CV (PDF)">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M14 3H6a1 1 0 0 0-1 1v16a1 1 0 0 0 1 1h12a1 1 0 0 0 1-1V8Z M14 3v5h5M9 12h6m-6 4h6"/></svg>
        CV
      </a>
    </nav>
  </header>
  <div class="columns">
    <aside aria-label="Profile">
      <img class="portrait" src="images/{{ site.author.avatar | replace: ' ', '%20' }}"
           alt="{{ page.title | escape }}" width="1843" height="2048" fetchpriority="high">
      <div class="identity">
        <p class="position">{{ page.position | escape }}</p>
        <p class="location">{{ page.location | escape }}</p>
        <address>
          <a href="mailto:{{ page.email | escape }}">
            <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="2" y="4" width="20" height="16" rx="2.5"/><path d="m3 6 9 7 9-7"/></svg>
            <span>{{ page.email | escape }}</span>
          </a>
          {% if site.author.github %}
          <a href="https://github.com/{{ site.author.github | escape }}">
            <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M9 19c-4.8 1.6-4.8-2.6-6.7-3.2M16 22v-3.5c0-1-.3-1.9-1-2.4 3.5-.4 6-2 6-6.1a4.8 4.8 0 0 0-1.3-3.5 5 5 0 0 0-.1-4S18.2 2.1 15.4 4a12 12 0 0 0-6.8 0C5.8 2.1 4.4 2.5 4.4 2.5a5 5 0 0 0-.1 4A4.9 4.9 0 0 0 3 10c0 4.1 2.5 5.7 6 6.1-.6.6-1 1.4-1 2.4V22"/></svg>
            GitHub
          </a>
          {% endif %}
        </address>
      </div>
    </aside>
    <main id="main">
      <section class="intro" aria-label="Biography">
        <p>I am an assistant professor in the <a href="{{ page.ies | escape }}">{{ page.center | escape }}</a>
          at {{ page.university | escape }}.</p>
        <p>{{ page.research | escape }}</p>
        <p>{{ page.background | escape }}</p>
      </section>
      <section id="working-papers" aria-labelledby="papers-title">
        <header class="section-head">
          <h2 id="papers-title">Working papers</h2>
          <button id="toggle-all" hidden type="button">Show all abstracts</button>
        </header>
        {% for paper in page.papers %}
        <article class="paper" id="{{ paper.id | escape }}" aria-labelledby="{{ paper.id | escape }}-title">
          <div class="citation">
            <h3 id="{{ paper.id | escape }}-title">
              {% assign display_title = paper.title | escape %}
              {% if paper.title.size > 70 %}
                {% assign display_title = display_title | replace_first: ': ', ': <br>' %}
              {% endif %}
              {% if paper.url and paper.url != empty %}
                <a href="{{ paper.url | escape }}"><span>{{ display_title }}</span>{% if paper.format %}&nbsp;<small>{{ paper.format | escape }}</small>{% endif %}</a>
              {% else %}
                {{ display_title }}
              {% endif %}
            </h3>
            {% if paper.coauthors and paper.coauthors != empty %}
            <p class="byline">with
              {% for name in paper.coauthors %}
                {%- unless forloop.first -%}
                  {%- if forloop.last %} and {% else %}, {% endif -%}
                {%- endunless -%}
                {%- assign profile = page.coauthor_links[name] -%}
                {% if profile %}<a href="{{ profile | escape }}">{{ name | escape }}</a>{% else %}{{ name | escape }}{% endif %}
              {%- endfor %}
            </p>
            {% endif %}
          </div>
          {% if paper.abstract %}
          <details>
            <summary aria-label="Abstract for {{ paper.title | escape }}">Abstract</summary>
            <div class="abstract">{{ paper.abstract | markdownify }}</div>
          </details>
          {% endif %}
        </article>
        {% endfor %}
      </section>
      <section id="teaching" aria-labelledby="teaching-title">
        <header class="section-head"><h2 id="teaching-title">Teaching</h2></header>
        <dl>
          {% for group in page.teaching %}
          <dt>{{ group.level | escape }}</dt>
          <dd>{{ group.courses | join: ", " | escape }}</dd>
          {% endfor %}
        </dl>
      </section>
    </main>
  </div>
  <footer>
    <span>© {{ site.time | date: "%Y" }} {{ page.title | escape }}</span>
    <a href="#top">Back to top</a>
  </footer>
  <script>
    // Each disclosure works without JavaScript. This adds the group action.
    const allButton = document.getElementById('toggle-all');
    const abstracts = Array.from(document.querySelectorAll('.paper details'));
    const allOpen = () => abstracts.every(item => item.open);
    const updateLabel = () => {
      allButton.textContent = allOpen() ? 'Hide all abstracts' : 'Show all abstracts';
    };
    if (abstracts.length > 1) {
      allButton.hidden = false;
      allButton.addEventListener('click', () => {
        const expand = !allOpen();
        abstracts.forEach(item => { item.open = expand; });
        updateLabel();
      });
      abstracts.forEach(item => item.addEventListener('toggle', updateLabel));
      updateLabel();
    }
  </script>
</body>
</html>
{:/nomarkdown}
