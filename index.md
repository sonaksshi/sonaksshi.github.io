# Sonakshi Yadav


<div class="portfolio-intro">

  <h2>About</h2>

  <p>
    I am a business consultant with over five years of experience across
    strategy, research and programme delivery in the climate risk and
    resilience domain.
  </p>

</div>

<hr>

<div class="portfolio-publications">

  <h2>Publications & Reports</h2>

  <p class="section-description">
    Selected research, publications, reports and knowledge products.
  </p>

  {% for group in site.data.publications %}

    <h3>{{ group.category }}</h3>

    <ul class="publication-list">

      {% for item in group.items %}

        <li>
          <div class="publication-title">

            {% if item.url %}
              <a href="{{ item.url }}" target="_blank">
                {{ item.title }}
              </a>
            {% else %}
              <strong>{{ item.title }}</strong>
            {% endif %}

          </div>

          {% if item.authors %}
            <div class="publication-meta">
              {{ item.authors }}
            </div>
          {% endif %}

          <div class="publication-meta">
            {% if item.publisher %}{{ item.publisher }}{% endif %}
            {% if item.year %} · {{ item.year }}{% endif %}
          </div>

          {% if item.description %}
            <p class="publication-description">
              {{ item.description }}
            </p>
          {% endif %}

        </li>

      {% endfor %}

    </ul>

  {% endfor %}

</div>

<hr>

<div class="portfolio-expertise">

  <h2>Areas of Work</h2>

  <p>
    Climate Risk & Resilience · Climate Strategy · Circular Economy ·
    Decarbonisation · Urban Resilience · Behavioural Insights ·
    Sustainable Development · Impact Measurement
  </p>

</div>

<hr>

<div class="portfolio-contact">

  <h2>Get in Touch</h2>

  <p>
    Interested in research, collaboration or conversations around
    climate strategy and resilience?
  </p>

  <p>
    <a href="mailto:YOUR_EMAIL">Email me</a>
    &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/YOUR-LINKEDIN/">LinkedIn</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/YOUR-GITHUB">GitHub</a>
  </p>

</div>
