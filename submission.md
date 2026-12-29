---
layout: default
published: false
title: "Submission"
description: "Call for papers and submission guidelines for VLSI-SoC 2026"
---

{% include hero-carousel.html %}

<!-- QUICK LOGO -->
{% include logo-bar.html %}
<!-- END QUICK LOGO -->

<!-- MAIN CONTENT -->
<div class="container" id="call4paper">
   <div class="justify-content-center txtcenter">
      <h2 class="ops-tt txtcenter mts-10">CALL FOR PAPERS</h2>
      <br />
      <p class="ops-t txtcenter same-line">You can <b>view</b> or <b>download</b> the <i>call for papers</i> <a
            style="a-no ops-t" target="_blank" href="{{ '/docs/VLSI-SOC-CFP.pdf' | relative_url }}">here <i
               class="fa fa-download same-line" aria-hidden="true"></i></a> </p>
      <p class="ops-tt txtcenter c-azure"><b>Research topics of interest include, but are not limited to:</b></p>
      <div class="row col-md-12 txtcenter mts-10" style="padding-bottom:80px">
         <div class="col-md-6 text-left">
            {% for track in site.data.topics.tracks limit:6 %}
            <details class="topic-spoiler wow fadeIn" data-wow-delay="0.1s">
               <summary class="ops-t">
                  <span class="topic-label"><b>Track {{ track.number }}:</b></span>
                  <span class="topic-title">{{ track.title }}</span>
               </summary>
               <p class="ops-t topic-description">{{ track.description }}</p>
               {% if track.subtopics %}
               <ul class="ops-t topic-subtopics">
                  {% for subtopic in track.subtopics %}
                  <li>{{ subtopic }}</li>
                  {% endfor %}
               </ul>
               {% endif %}
            </details>
            {% endfor %}
         </div>
         <div class="col-md-6 text-left">
            {% for track in site.data.topics.tracks offset:6 %}
            <details class="topic-spoiler wow fadeIn" data-wow-delay="0.1s">
               <summary class="ops-t">
                  <span class="topic-label"><b>Track {{ track.number }}:</b></span>
                  <span class="topic-title">{{ track.title }}</span>
               </summary>
               <p class="ops-t topic-description">{{ track.description }}</p>
               {% if track.subtopics %}
               <ul class="ops-t topic-subtopics">
                  {% for subtopic in track.subtopics %}
                  <li>{{ subtopic }}</li>
                  {% endfor %}
               </ul>
               {% endif %}
            </details>
            {% endfor %}
         </div>
      </div>
      <br />
   </div>
</div>

{% assign camera_ready_deadline = "" %}
{% for cat in site.data.deadlines.categories %}
  {% for deadline in cat.deadlines %}
    {% if deadline.label == "Camera ready" %}
      {% assign camera_ready_deadline = deadline.date %}
    {% endif %}
  {% endfor %}
{% endfor %}
<div class="bxshadow-top bg-gray-ns">
   <div class="container" style="padding-top:80px">
      <div class="justify-content-center txtcenter" id="authorguide">
         <div class="row col-md-12">
            <div class="col-md-4 align-left-mobile" style="text-align:right;">
               <i class="fa fa-info-circle inline-mobile" style="display:none;color:black" aria-hidden="true"></i>
               <p class="ops c-orange inline-mobile"><b>DEADLINES</b></p>
            </div>
            <div class="col-md-8" style="text-align:left;border-left: solid 1px #E85F28">
               <p class="ops-2t"><b>{% assign reg = site.data.deadlines.categories | first %}{% for deadline in reg.deadlines %}{{ deadline.label }}: {{ deadline.date }}{% unless forloop.last %}<br />{% endunless %}{% endfor %}</b></p>
            </div>
         </div><br /><br />
         <h3 id="committee" class="ops-tt txtcenter">AUTHORS' GUIDELINES</h3>
         <br />
         <div class="row col-md-12">
            <div class="col-md-4 align-left-mobile" style="text-align:right;">
               <i class="fa fa-info-circle inline-mobile" style="display:none;color:black" aria-hidden="true"></i>
               <p class="ops c-azure inline-mobile"><b>PAPERS SUBMISSION</b></p>
            </div>
            <div class="col-md-8" style="text-align:left;border-left: solid 1px #477ED2">
               <p class="ops-2t">Papers should present original research and industrial results not published or
                  submitted for publication in other forums. Electronic submission in PDF format to
                  <a class="a-no ops" href="[https://easychair.org/conferences/?conf=vlsisoc20270](https://easychair.org/conferences/?conf=ifipieeevlsisoc2027)"> easychair VLSI-SOC
                     2026 </a> website is required. The proceedings will be published by IEEE and will be made
                  available through IEEE Xplore.
                  A selection of the conference best papers will be invited to submit an extended version to be
                  included as chapters of a book to be published by Springer.
               </p>
            </div>
         </div>
         <br />
         <div class="row col-md-12">
            <div class="col-md-4 align-left-mobile" style="text-align:right;">
               <i class="fa fa-info-circle inline-mobile" style="display:none;color:black" aria-hidden="true"></i>
               <p class="ops c-azure inline-mobile"><b>PAPERS FORMAT</b></p>
            </div>
            <div class="col-md-8" style="text-align:left;border-left: solid 1px #477ED2">
               <p class="ops-2t">Papers should not exceed 4 pages + 1 page with only references (single-spaced, 2 columns, 10pt font). Submissions
                  should be camera-ready, following the IEEE proceedings specifications.</p>
            </div>
         </div>
         <br />
         <div class="row col-md-12">
            <div class="col-md-4 align-left-mobile" style="text-align:right;">
               <i class="fa fa-info-circle inline-mobile" style="display:none;color:black" aria-hidden="true"></i>
               <p class="ops c-azure inline-mobile"><b>PAPERS PUBBLICATION AND SPEAKERS REGISTRATION</b></p>
            </div>
            <div class="col-md-8" style="text-align:left;border-left: solid 1px #477ED2">
               <p class="ops-2t">Papers will be accepted for regular or poster presentation at the conference. Every
                  accepted paper MUST have at least one author
                  registered at the conference by the time the camera-ready paper is submitted; the registered author
                  is also expected to attend the conference and present the paper. A limited
                  number of travel grants are available to needy PhD students from emerging countries.
               </p>
            </div>
         </div>
         <br />
         <div class="row col-md-12">
            <div class="col-md-4 align-left-mobile" style="text-align:right;">
               <i class="fa fa-info-circle inline-mobile" style="display:none;color:black" aria-hidden="true"></i>
               <p class="ops c-azure inline-mobile"><b>INSTRUCTIONS FOR ACCEPTED PAPERS</b></p>
            </div>
            <div class="col-md-8" style="text-align:left;border-left: solid 1px #477ED2">
               <p class="ops-2t">
                  These instructions apply to accepted <b>regular</b> and <b>poster</b> papers (special session
                  proposals are not treated as camera-ready papers at this stage). You can <b>view</b> or
                  <b>download</b> the full camera-ready instructions
                  <a class="a-no ops" target="_blank" href="{{ '/docs/VLSI-SoC_2026_Camera-Ready_Instructions.pdf' | relative_url }}">here <i
                        class="fa fa-download same-line" aria-hidden="true"></i></a>.
               </p>
               <p class="ops-2t">
                  <b>Camera-ready deadline:</b> {{ camera_ready_deadline }}<br />
                  <b>Page limit:</b> 4 pages plus 1 additional page containing only references<br />
                  <b>Format:</b> IEEE conference format, single-spaced, two columns, 10 pt font<br />
                  <b>PDF validation:</b> final PDFs must be validated through IEEE PDF eXpress<br />
                  <b>Submission:</b> final papers must be submitted through the EasyChair proceedings author role for
                  IFIP/IEEE VLSI-SoC 2026<br />
                  <b>Copyright:</b> the IEEE electronic copyright form must be completed through the
                  EasyChair/IEEE workflow<br />
                  <b>Registration:</b> at least one author of each accepted paper must register by the camera-ready
                  deadline and is expected to attend and present the paper
               </p>
            </div>
         </div>
         <br /><br />
      </div>
   </div>
   <div class="bxshadow-top bg-white-ns">
      <div class="container" style="padding-top:80px">
         <div class="justify-content-center" id="cameraready">
            <h3 id="committee" class="ops-tt txtcenter">CAMERA-READY SUBMISSIONS</h3>
            <br />
            <p class="ops-tt txtcenter c-azure">
               Camera-ready deadline: <b>{{ camera_ready_deadline }}</b>
            </p>
            <p class="ops-2t txtcenter">
               Final papers must be submitted through the
               <a class="a-no ops" href="https://easychair.org/conferences/?conf=vlsisoc20270">EasyChair
                  proceedings author role</a> for IFIP/IEEE VLSI-SoC 2026, after validation through IEEE PDF
               eXpress and completion of the IEEE electronic copyright form via the EasyChair/IEEE workflow. See
               the <a class="a-no ops" target="_blank" href="{{ '/docs/VLSI-SoC_2026_Camera-Ready_Instructions.pdf' | relative_url }}">full
                  instructions <i class="fa fa-download same-line" aria-hidden="true"></i></a> for details.
            </p>
         </div>
      </div>
   </div>
</div>
