# Sonakshi Yadav


<div class="portfolio-intro">

 

  <p>
Hi, I am Sonakshi. I am a business consultant working in climate change advisory. Previously in my career, I was a researcher and strategist in the impact sector, making sense of how climate change is transforming public infrastructure, livelihoods, and institutional design. 
  </p>
  <p>
This is the “corporate” introduction that I use generally. But I feel the more interesting parts of my work and trajectory - what do I really do? why this? and what next? - get flattened out, so I am using this platform to go into those details with the hope that others will find value in reading about my experiences and motivations, and as an opportunity to reflect on my own work. 
</p>

<p>
At the age of 18, I set out to figure out a career for myself in the business of “saving the world”. I wanted to commit myself to the work and find my space in this landscape by starting work early and getting on-ground experience. Thankfully, Chintan let me in and I got to research and conceptualise their advocacy campaign on plastic waste management. At the same time, I spent my first year of college exploring social entrepreneurship with Enactus. Not much came out of that but I was exposed to a whole different underbelly of the city of Delhi that needed solving - patient and structural problem solving that we had no chance of actually doing.
</p>

<p> These early experiences defined my career goals (or the calling of my life as I thought of it then) for the next few years. Extensive field visits across Delhi during Enactus years had exposed me to entire communities excluded from access to public service delivery systems, localities that had waste dumped all over their broken streets, and taps that let out yellow water. This along with hearing Sunita Narain speak about how the climate crisis is first an urban management crisis. Communities were already facing the double impacts of existing vulnerabilities and climate change hazards. I wanted to lead research and projects to support climate adaptation for vulnerable groups. 
</p>
<p>This is the mandate I gave myself and thankfully found myself at the right places eventually. TIDE - a non-profit based in Bangalore - hired me to support two municipal councils in Karnataka implement an integrated water and waste management system. It was a visionary project led by BORDA South Asia - the pioneers of WASH service access to communities across the world - they had identified cities with a population less than 1 lakh and started work with them early to build robust WASH infrastructure that could support sustainable and well-managed growth for its citizens over the years. I helped a municipality figure out how they could put the systems in place to sustain Open Defecation Free ++ status, analysed their budgets to streamline fiscal management for waste management, guided RfP processes to onboard a GPS-enabled fleet for waste collection, and supported the scoping for legacy waste remediation.
</p><p>
The research experience got me into the World Bank’s Solid Waste Management team, which allowed me to zoom-out and process the problem statement from a global perspective. We developed waste sector emission projections for lower-middle income and low-income countries that had me researching national policies, NDCs, and growth patterns to develop correct assumptions for projections. I led the team’s collaboration with the behavioural science unit at the Bank and we identified potential pathways for municipalities to design improved waste management systems through integration of behavioural elements. Before I ultimately moved out, I worked end-to-end on the global waste dataset and report that World Bank publishes every 5-6 years - validating and reconciling large scale data, developing estimations, drafting chapters of the report based on our analysis and leading the data management throughout this cycle. 
</p><p>
During my last year at the Bank, I leveraged the flexibility in my contract to take up a new project - this time with a trade union of informal women workers that wanted to improve institutional capacity to identify and address the threat that climate change posed to women-led micro-enterprises. This was finally the opportunity to support structural climate adaptation for vulnerable groups in the realest sense - and I took it up in an instant despite the possibility of doubling my own workload.
</p>

</div>

<hr>

<div class="portfolio-publications">

  <h2>Check out some of my published work here:</h2>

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
    Climate Risk & Resilience · Sustainability Strategy · Circular Economy ·
    Industrial Decarbonisation · Urban Resilience · Impact Measurement · Labour and heat · Social Enterprises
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
