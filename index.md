---
title: Xiāqiú's Website
---

## 🏳️‍⚧️ About Me

{% include profile-card.html %}

Welcome to my personal website! My nickname is <ruby>Xiāqiú<rt>虾球</rt></ruby>, which is short for my original online name <ruby>Xiāyígònghéqiú<rt>虾夷共和球</rt></ruby>. I've been using it for a long time, so please just call me <ruby>Xiāqiú<rt>虾球</rt></ruby>.

I'm a transfeminine student of business with an Accounting Professional Qualification. I'm currently based in Shandong, China, and preparing to pursue postgraduate studies. I'm also an Esperantist who is interested in languages and a Minecraft player whose JEID is `XiaYiGongHeQiu` and whose BEID is `XiaYGHQiu`. I wish that one day I could help others with my professional abilities. *:3*

I built this site to introduce myself and share my blog posts. Thanks for stopping by!

## 📝 [Blog](/blog.html)
### Recent Articles

<ul>
  {% for post in site.posts limit:3 %}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>

## 🧩 [Widgets](/widgets.html)
### Recent Widgets

{% assign widgets = site.data.widgets | sort: "date" | reverse %}
<ul>
  {% for w in widgets limit:3 %}
    <li>
      {%- if w.ruby -%}
        <ruby><a href="{{ w.link }}">{{ w.name }}</a><rt>{{ w.ruby }}</rt></ruby>
      {%- else -%}
        <a href="{{ w.link }}">{{ w.name }}</a>
      {%- endif -%}
       — {{ w.description }}
    </li>
  {% endfor %}
</ul>

## 🧧 <ruby>Spare some change? Buy me a coffee!<rt>如果有闲钱，欢迎请我喝杯赛博咖啡~</rt></ruby>
<img src="/images/weixinzanshangma.png" 
     alt="🦐🍥的微信赞赏码" 
     width="150" 
     style="display: block; margin: 0 auto;">

<small style="color:#aaa;">De la 10-a de Aŭgusto de la jaro 2026-a</small>
