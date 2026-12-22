---
layout: default
---



<img id="pic" alt="Random picture" style="max-width:100%">

<script>
{% assign found = site.static_files | where_exp: "f", "f.path contains '/images/'" | map: "path" %}
const pics = {{ found | jsonify }};
const pick = pics[Math.floor(Math.random() * pics.length)];
document.getElementById('pic').src = "{{ site.baseurl }}" + pick;
</script>

<h1 style="color: #cc0000;">Jorian Benke</h1> 


<h1 style="color: #cc0000;">Overview</h1>
<h2 style="color: #000000;">I'm Jorian, a SM student at MIT in AeroAstro doing particle physics research with Professor Christoph Paus. I graduated from MIT with my SB in 2025 double majoring in Course 8 (physics) and Course 16 (AeroAstro). I've done a lot of different things from rocketry to radio astronomy to now particle physics. </h1>


