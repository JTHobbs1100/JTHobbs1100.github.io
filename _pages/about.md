---
permalink: /
# title: <h1 style="font-family:'Courier New'">Hello, world! </h1>
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

> "...a decidedly queer approach can question the very logics of visibility with which algorithmic systems and AI are trained." 
> --- <a href="https://www.taylorfrancis.com/chapters/oa-edit/10.4324/9781003357957-1/introduction-michael-klipphahn-karge-ann-kathrin-koster-sara-morais-dos-santos-bruss" style="font-style: normal;"> Klipphahn-Karge et al. </a>

My name is Jacob Hobbs! I'm currently working as a Software Engineer for <a href="https://www.costargroup.com/">CoStar Group</a> in Arlington, VA just outside of Washington, DC. I graduated with High Distinction from the University of Virginia in 2025 (<a href="https://doi.org/10.18130/f4gz-t155">read my thesis on <i>Theories of 'Sexuality' in NLP Bias Research</i></a>). Outside of work, I'm a visiting researcher at Carnegie Mellon University and work heavily with <a href="https://www.queerinai.com/">Queer in AI</a>. I'm currently working on understanding why, and under what conditions, LGBTQ+ people turn to AI chatbots for sensitve topics related to <a href="https://arxiv.org/abs/2611.08854">health and relationships</a>. I'm particularly interested in complex scenarios where a user's positionality can reasonably change an LLM's response.

## Research Interests
Large language models increasingly mediate how people find information about identity, health, and community, yet we have few reliable ways to measure how these systems represent and fail queer and gender-diverse people. <b>My research asks how we can collaboratively build AI technology and model evaluations that are grounded in the lived experiences of marginalized communities.</b> I am equally interested in how this research can enable <b>greater social connectedness, open industry collaboration, and well-informed policy</b>. 

My research interests cover three connected topics: (1) community-grounded methods for defining and measuring identity-based harms in NLP, (2) analyzing how AI is used in specific cultural and community contexts through a human-centered approach, and (3) bridging research, policy, and industry to build accessible, deployable evaluations of model values and specific subgroup harms. 

## Publications {#publications}

{% for post in site.publications reversed %}
  {% unless forloop.first %}
<div style="margin-bottom: 1.5em;"></div>
  {% endunless %}
  {% include archive-single.html %}
{% endfor %}

## Teaching {#teaching}

{% for post in site.teaching reversed %}
  {% unless forloop.first %}
<div style="margin-bottom: 1em;"></div>
  {% endunless %}
  {% include archive-single.html %}
{% endfor %}

## Press {#press}

{% for post in site.press reversed %}
  {% unless forloop.first %}
<div style="margin-bottom: 1em;"></div>
  {% endunless %}
  {% include archive-single.html %}
{% endfor %}