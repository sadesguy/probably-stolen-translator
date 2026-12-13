---
layout: default
lang: en
permalink: /advanced-en.html
---
{% capture manual %}{% include_relative ADVANCED.en.md %}{% endcapture %}
{{ manual | replace: '(GUIDE.en.md)', '(en.html)' | replace: '(ADVANCED.md)', '(advanced.html)' }}
