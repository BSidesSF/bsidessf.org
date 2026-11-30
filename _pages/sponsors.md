---
layout: page
title: "Sponsors"
---

Thank you to our many sponsors for making BSidesSF possible over the years.

We are getting set up for BSidesSF 2027, April 3-4 at Pier 27.

Sponsorship will be available soon, keep an eye on this space.

If you have questions, please 
reach out to the team: sponsors@bsidessf.org


{% comment %}
Our fantastic sponsors make BSidesSF financially possible year after year --
none of this is possible without them!

Sponsorships for BSidesSF 2026 are sold out. Considering joining us as a
<a href="/friends">Friend of BSidesSF</a>.

{% for class in site.data.sponsors.levels %}
  <div style="text-align: center;" class="sponsors {{ class.class }}">
    {% if class.level %}
      <h1>{{ class.level }}</h1>
    {% endif %}
    <div class="row">
      {% for sponsor in class.sponsors %}
        {% if sponsor.break %}
          </div><div class="row">
          {% continue %}
        {% endif %}
        <div class="column">
          {% if sponsor.type %}
            <h1 class="sponsors">{{ sponsor.type }}</h1>
          {% endif %}
          {% if sponsor.name == "Could Be You!" %}
            <a href="{{ site.data.sponsors.sponsorship_kit_url }}" target="_blank">
          {% else %}
            <a href="{{ sponsor.href }}" target="_blank">
          {% endif %}
            <div class="imgdiv">
              {% if sponsor.logo %}
                <img src="{{ site.url }}{{baseurl}}{{ sponsor.logo }}" alt="{{ sponsor.name }}" title="{% if sponsor.text %}{{ sponsor.text }}{% else %}{{ sponsor.name }}{% endif %}" />
              {% else %}
                <p><strong>{{ sponsor.name }}</strong></p>
              {% endif %}
            </div>
          </a>
        </div>
      {% endfor %}
    </div>
  </div>
{% endfor %}
{% endcomment %}
