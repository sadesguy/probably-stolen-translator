---
layout: default
lang: ru
permalink: /advanced.html
---
{% capture manual %}{% include_relative ADVANCED.md %}{% endcapture %}
{{ manual | replace: '(README.md)', '(./)' | replace: '(ADVANCED.en.md)', '(advanced-en.html)' }}
