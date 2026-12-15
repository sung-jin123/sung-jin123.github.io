---
layout: default
description: "SungJin Han — bendable capacitive proximity sensors, embedded systems, sensor fusion, and reactive robot control for safe human–robot interaction."
---

<section class="research-hero container">
<div class="research-intro">
<p class="eyebrow">Robotics research & engineering</p>
<h1>SungJin Han<span class="name-ko">한성진</span></h1>
<p class="research-headline">Proximity sensing.<br><span>Safe reactive motion.</span></p>
<p class="research-description">I design bendable capacitive proximity sensors and connect them to real-time robot control — from embedded signal processing and sensor fusion to reactive obstacle avoidance.</p>
<p class="research-affiliation">M.S. Student in Intelligent Robotics<br>Sungkyunkwan University</p>
<div class="research-actions"><a class="research-button" href="{{ '/projects/rmpflow-safe-reactive-motion/' | relative_url }}">Explore the research ↗</a><a class="research-text-link" href="{{ '/about/' | relative_url }}">About me →</a></div>
</div>
<figure class="research-hero-media">
<div class="image-label">Bendable proximity sensor · UR10</div>
<img src="{{ '/assets/images/projects/proximity-validation/sensor-mounted.webp' | relative_url }}" alt="Bendable capacitive proximity sensors mounted around the links of a UR10 manipulator" width="1600" height="665" fetchpriority="high">
<figcaption>Surface-mounted sensing for pre-contact perception and reactive control.</figcaption>
<a href="{{ '/projects/rmpflow-safe-reactive-motion/' | relative_url }}">From sensor design to real-robot validation →</a>
</figure>
</section>

<section class="research-process container" aria-label="Research workflow">
<div><span>01 / Design</span><p>Bendable sensor & PCB</p></div>
<div><span>02 / Embedded</span><p>STM32 · I2C · CAN</p></div>
<div><span>03 / Perception</span><p>Distance estimation & fusion</p></div>
<div><span>04 / Control</span><p>RMPflow reactive avoidance</p></div>
</section>

<section class="research-section container" id="research">
<div class="research-section-heading"><div><p class="eyebrow">Selected work</p><h2>Research & projects</h2></div><a href="{{ '/projects/' | relative_url }}">View all projects →</a></div>
<div class="research-project-grid">
{% assign ordered_projects = site.projects | sort: 'order' %}
{% for project in ordered_projects %}
<article class="research-project-card">
<a class="research-card-image" href="{{ project.url | relative_url }}" tabindex="-1" aria-hidden="true"><img src="{{ project.featured_image | relative_url }}" alt="" loading="lazy"></a>
<div class="research-card-copy"><p class="eyebrow">{{ project.kicker }}</p>
<h3><a href="{{ project.url | relative_url }}">{{ project.title }} ↗</a></h3>
<p>{{ project.description }}</p>
<p class="research-card-role"><strong>My contribution</strong> {{ project.contribution_summary }}</p>
</div></article>
{% endfor %}
</div>
</section>

<section class="research-section container">
<div class="research-section-heading"><div><p class="eyebrow">Real-robot validation</p><h2>Perception translated into motion</h2></div></div>
<div class="validation-grid">
<a class="validation-item" href="{{ '/projects/safe-e-stop-hri/#mobile-robot-validation' | relative_url }}"><img src="{{ '/assets/images/projects/proximity-validation/mobile-static.webp' | relative_url }}" alt="Mobile robot approaching a box in a static-obstacle emergency-stop experiment" loading="lazy"><h3>Stop before contact</h3><p>AMR validation with static obstacles and sudden human approach.</p></a>
<a class="validation-item" href="{{ '/projects/rmpflow-safe-reactive-motion/#experimental-validation' | relative_url }}"><img src="{{ '/assets/images/projects/proximity-validation/pick-and-place.webp' | relative_url }}" alt="Five stages of UR10 pick-and-place with proximity-based avoidance" loading="lazy"><h3>Avoid while continuing the task</h3><p>UR10 reactive avoidance during a multi-stage pick-and-place task.</p></a>
</div>
</section>

<section class="research-section container" id="publications">
<div class="research-section-heading"><div><p class="eyebrow">Research output</p><h2>Publications</h2></div></div>
{% include publications.html %}
</section>

<section class="research-section container">
<div class="research-section-heading"><div><p class="eyebrow">Engineering toolkit</p><h2>Technical expertise</h2></div></div>
<div class="expertise-grid">
<div><h3>Robotics & control</h3><p>ROS1 / ROS2, RMPflow, reactive control, Gazebo, Isaac Sim</p></div>
<div><h3>Sensing & embedded</h3><p>Capacitive–ToF fusion, Altium, STM32CubeIDE, I2C, CAN</p></div>
<div><h3>Software & design</h3><p>Python, C / C++, MATLAB, LabVIEW, PyTorch, Inventor, UG NX</p></div>
</div>
</section>
<section class="research-contact container"><h2>Let’s talk robotics.</h2><a href="mailto:{{ site.email }}">{{ site.email }} ↗</a></section>
