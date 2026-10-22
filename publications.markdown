---
layout: page
title: Publications
permalink: /publications/
years:
  - 2026
  - 2025
  - 2024
  - 2023
  - 2022
---
<link rel="icon" href="{{ "./favicon-32x32.png" | relative_url }}" type="image/x-icon">

<h2> Publications </h2>

<ul style="list-style: none; padding-left: 0;display:table-row;">
  {% assign sortedpublications = site.publications | sort: 'date' | reverse %}

  <h4> Refereed publications </h4>
  {% for year in page.years %}
    <ul style="list-style-type: none;">
    {% for publication in sortedpublications %}
        {% capture pubyear %}{{ publication.date | date: "%Y" }}{% endcapture %}
        {% if publication.type == "conference" or publication.type == "workshop" or publication.type == "journal" %}
          {% if publication.status == "Done" and  pubyear contains year %}
            <li style="margin-top: 20px; margin-bottom: 20px;">
              <b><a href="{{ publication.pdf }}" style="color:#0089cf">{{ publication.title }}</a></b> <br>
              {% for author in publication.authors %}
                {% if author == "Krijn Doekemeijer" %}
                  <u>{{ author -}}</u>{% unless forloop.last -%},{% endunless %}
                {% else %}
                  {{ author -}}{% unless forloop.last -%},{% endunless %}
                {% endif %}
              {% endfor %}
              ({{ publication.date | date: "%Y %B" }}) <br>
              <i style="color:#868e96">{{ publication.conference }}</i> <br>
              {% if publication.other != ""%}
                <b> {{ publication.other }} </b><br>
              {% endif %}
              <div style="word-space: 10px;">
                {% if publication.pdf %}
                  <a href="{{ publication.pdf }}" style="color:#009988">PDF</a>
                {% endif %}
                {% if publication.code %}
                  <a href="{{ publication.code }}" style="color:#009988">Code</a>
                {% endif %}
                <a href="{{ publication.url }}" style="color:#009988">More</a>
              </div>
            </li>
          {% else %}
          {% endif %}
        {% else %}
        {% endif %}
    {% endfor %}
    </ul>
  {% endfor %}

  <h4> Preprints (not peer-reviewed) </h4>
  {% for year in page.years %}
    <ul style="list-style-type: none;">
    {% for publication in sortedpublications %}
        {% capture pubyear %}{{ publication.date | date: "%Y" }}{% endcapture %}
        {% if publication.type == "preprint" %}
          {% if publication.status == "Done" and  pubyear contains year %}
            <li style="margin-top: 20px; margin-bottom: 20px;">
              <b><a href="{{ publication.pdf }}" style="color:#0089cf">{{ publication.title }}</a></b> <br>
              {% for author in publication.authors %}
                {% if author == "Krijn Doekemeijer" %}
                  <u>{{ author -}}</u>{% unless forloop.last -%},{% endunless %}
                {% else %}
                  {{ author -}}{% unless forloop.last -%},{% endunless %}
                {% endif %}
              {% endfor %}
              ({{ publication.date | date: "%Y %B" }}) <br>
              <i style="color:#868e96">{{ publication.conference }}</i> <br>
              {% if publication.other != ""%}
                <b> {{ publication.other }} </b><br>
              {% endif %}
              <div style="word-space: 10px;">
                {% if publication.pdf %}
                  <a href="{{ publication.pdf }}" style="color:#009988">PDF</a>
                {% endif %}
                {% if publication.code %}
                  <a href="{{ publication.code }}" style="color:#009988">Code</a>
                {% endif %}
                <a href="{{ publication.url }}" style="color:#009988">More</a>
              </div>
            </li>
          {% else %}
          {% endif %}
        {% else %}
        {% endif %}
    {% endfor %}
    </ul>
  {% endfor %}

  <h4> Other </h4>
  {% for year in page.years %}
    <ul style="list-style-type: none;">
    {% for publication in sortedpublications %}
        {% capture pubyear %}{{ publication.date | date: "%Y" }}{% endcapture %}
        {% if publication.type == "thesis" %}
          {% if publication.status == "Done" and  pubyear contains year %}
            <li style="margin-top: 20px; margin-bottom: 20px;">
              <b><a href="{{ publication.pdf }}" style="color:#0089cf">{{ publication.title }}</a></b> <br>
              {% for author in publication.authors %}
                {% if author == "Krijn Doekemeijer" %}
                  <u>{{ author -}}</u>{% unless forloop.last -%},{% endunless %}
                {% else %}
                  {{ author -}}{% unless forloop.last -%},{% endunless %}
                {% endif %}
              {% endfor %}
              ({{ publication.date | date: "%Y %B" }}) <br>
              <i style="color:#868e96">{{ publication.conference }}</i> <br>
              {% if publication.other != ""%}
                <b> {{ publication.other }} </b><br>
              {% endif %}
              <div style="word-space: 10px;">
                {% if publication.pdf %}
                  <a href="{{ publication.pdf }}" style="color:#009988">PDF</a>
                {% endif %}
                {% if publication.code %}
                  <a href="{{ publication.code }}" style="color:#009988">Code</a>
                {% endif %}
                <a href="{{ publication.url }}" style="color:#009988">More</a>
              </div>
            </li>
          {% else %}
          {% endif %}
        {% else %}
        {% endif %}
    {% endfor %}
    </ul>
  {% endfor %}

</ul>

<h2> Talks </h2>

<ul style="list-style: none; padding-left: 0;display:table-row;">

<h4> International Venues </h4>
<ul style="list-style-type: none;">

  <li style="margin-top: 0px; margin-bottom: 20px;">
    <b><a href="{{ site.url }}/downloads/talk_iiswc_2026.pdf" style="color:#0089cf">Talk — Characterizing Energy Efficiency Trade-offs in the Linux Storage Stack for Flash-based NVMe SSDs </a></b> <br>
    Joseph Kanichai, <u>Krijn Doekemeijer</u>, Steven van der Vlugt, Dante Niewenhuis, Tiziano De Matteis, Animesh Trivedi (2026 September)<br>
    <i style="color:#868e96">In 2026 IEEE International Symposium on Workload Characterization (IISWC), Boulder, CO, USA</i><br>
  </li>

  <li style="margin-top: 0px; margin-bottom: 20px;">
    <b><a href="{{ site.url }}/downloads/talk_iiswc_2025.pdf" style="color:#0089cf">Talk — Does Linux Provide Performance Isolation for NVMe SSDs? Configuring cgroups for I/O Control in the NVMe Era </a></b> <br>
    <u>Krijn Doekemeijer</u>, Zebin Ren, Tiziano De Matteis, Balakrishnan Chandrasekaran, Animesh Trivedi (2025 October)<br>
    <i style="color:#868e96">In 2025 IEEE International Symposium on Workload Characterization (IISWC), Irvine, CA, USA</i><br>
  </li>

  <li style="margin-top: 0px; margin-bottom: 20px;">
    <b><a href="{{ site.url }}/downloads/talk_systor_2024.pdf" style="color:#0089cf">Talk — Exploring I/O Management Performance in ZNS with ConfZNS++</a></b> <br>
    <u>Krijn Doekemeijer</u>, Dennis Maisenbacher, Zebin Ren, Nick Tehrany, Matias Bjørling, Animesh Trivedi (2024 September)<br>
    <i style="color:#868e96">In Proceedings of the 17th ACM International Conference on Systems and Storage (SYSTOR'24), Virtual, Israel</i><br>
  </li>

  <li style="margin-top: 0px; margin-bottom: 20px;">
    <b><a href="{{ site.url }}/downloads/talk_zwal_2024.pdf" style="color:#0089cf">Talk — ZWAL: Rethinking Write-ahead Logs for ZNS SSDs with Zone Appends</a></b><br>
    <u>Krijn Doekemeijer</u>, Zebin Ren, Nick Tehrany, Animesh Trivedi (2024 April)<br>
    <i style="color:#868e96">4th Workshop on Challenges and Opportunities of Efficient and Performant Storage Systems (CHEOPS'24) at EuroSys 2024, Athens, Greece</i><br>
  </li>

  <li style="margin-top: 0px; margin-bottom: 20px;">
    <b><a href="{{ site.url }}/downloads/talk_cluster_2023.pdf" style="color:#0089cf">Talk — Performance Characterization of NVMe Flash Devices with Zoned Namespaces (ZNS)</a></b><br>
    <u>Krijn Doekemeijer</u> Nick Tehrany, Balakrishnan Chandrasekaran, Matias Bjørling, Animesh Trivedi (2023 November)<br>
    <i style="color:#868e96">2023 IEEE International Conference on Cluster Computing (CLUSTER), Santa Fe, NM, USA</i> <br>
  </li>
</ul>

<h4> Dutch Venues </h4>
<ul style="list-style-type: none;">

  <li style="margin-top: 20px; margin-bottom: 20px;">
    <b><a href="{{ site.url }}/downloads/poster_ictopen_2025.pdf" style="color:#0089cf">Poster — Exploring I/O Management Performance in ZNS with ConfZNS++</a></b><br>
    <i style="color:#868e96">ICT.OPEN'25, Utrecht, The Netherlands</i> <br>
  </li>

  <li style="margin-top: 0px; margin-bottom: 20px;">
    <b><a href="{{ site.url }}/downloads/talk_compsys_2024.pdf" style="color:#0089cf">Talk — ZWAL: Rethinking Write-ahead Logs for ZNS SSDs with Zone Appends</a></b><br>
    <i style="color:#868e96">CompSys'24, Sint michielsgestel, The Netherlands</i> <br>
  </li>

  <li style="margin-top: 20px; margin-bottom: 20px;">
    <b><a href="{{ site.url }}/downloads/poster_ictopen_2024.pdf" style="color:#0089cf">Poster — Performance Characterization of NVMe Devices with Zoned Namespaces (ZNS)</a></b><br>
    <i style="color:#868e96">ICT.OPEN'24, Utrecht, The Netherlands</i> <br>
  </li>

  <li style="margin-top: 20px; margin-bottom: 20px;">
    <b><a href="{{ site.url }}/downloads/talk_compsys_2023.pdf" style="color:#0089cf">Talk — TropoDB: Design, Implementation and Evaluation of a KV-Store for Zoned Namespace SSDs</a></b><br>
    <i style="color:#868e96">CompSys'23, Soesterberg, The Netherlands</i> <br>
  </li>

  <li style="margin-top: 20px; margin-bottom: 20px;">
    <b><a href="{{ site.url }}/downloads/poster_ictopen_2023.pdf" style="color:#0089cf">Poster — TropoDB: Design, Implementation and Evaluation of a KV-Store for Zoned Namespace Devices</a></b><br>
    <i style="color:#868e96">ICT.OPEN'23, Utrecht, The Netherlands</i> <br>
  </li>
</ul>
</ul>
