---
title: CV
description: My academic CV
featured_image: /images/germany.jpg
---

The below PDF viewer does not work properly on certain devices and browsers. <a href="/misc/CV.pdf?v={{ site.time | date: '%s' }}" target="_blank">Then you can view the PDF here</a>. You can also <a href="/misc/CV.pdf?v={{ site.time | date: '%s' }}" download="Jesper Bojeryd CV.pdf">download my CV here</a>.


&nbsp; 

<div class="cv-container">
  <style>
    .cv-container {
      height: min(1070px, 85vh);  /* 870px if possible, otherwise fill remaining space */
      display: flex;
      align-items: center;       /* Center the content */
      flex-direction: column;
    }

    .cv-iframe {
      width: 100%;
      max-width: 900px;          /* optional: limit width so it's not too wide */
      height: min(1070px, 100%);  /* 870px if possible, otherwise fill remaining space */
      border: none;
    }
  </style>

  <iframe
    src="/misc/CV.pdf?v={{ site.time | date: '%s' }}#toolbar=0&navpanes=0&scrollbar=0&zoom=40"
    class="cv-iframe"
    frameborder="0"
    allowfullscreen
  ></iframe>
</div>
