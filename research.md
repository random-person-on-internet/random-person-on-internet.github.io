---
layout: default
title: Research
permalink: /research/
eyebrow: Research and technical work
description: Research experience, the methods I explored, and the questions that continue to interest me.
---

<section class="content-panel research-lead">
  <div class="research-topline">
    <span class="research-meta">IIT Ropar · May–July 2025</span>
    <span class="research-status">Research internship</span>
  </div>
  <h2>Speech Completion Prediction</h2>
  <p>During my research internship at IIT Ropar, I worked on a system for analysing spoken-conversation transcripts, discovering topic structure, generating topic labels, and estimating how a conversation progresses. The project brought together NLP experimentation, sequential modelling, and a web application for running and inspecting the pipeline.</p>
  <p class="muted">Under Prof. Sudarshan Iyengar, with mentorship from Prof. Shivani Aggarwal.</p>
  <div class="project-actions">
    <a class="button button-primary" href="https://github.com/random-person-on-internet/Speech-Completition-Prediction" target="_blank" rel="noopener noreferrer">Complete project repository ↗</a>
    <a class="button" href="{{ '/assets/files/IIT_Ropar_Project_Report.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">Internship report (PDF) ↗</a>
  </div>

  <section class="research-section">
    <div class="section-heading"><h2>Problem and approach</h2></div>
    <p class="research-intro">The aim was to move beyond treating a transcript as a flat sequence of text. I explored how a system could identify coherent topics across a conversation, produce useful labels for them, and estimate the speaker's progress through the overall discussion.</p>
    <div class="research-grid">
      <article class="research-card">
        <p class="research-index">01 · Data and representation</p>
        <h3>Transcript preparation and embeddings</h3>
        <p>Collected and converted speech transcripts, cleaned and segmented the text, and generated sentence-level representations using Sentence Transformers. The project used the all-MiniLM-L6-v2 model in the final embedding and clustering workflow.</p>
      </article>
      <article class="research-card">
        <p class="research-index">02 · Topic segmentation</p>
        <h3>Grouping related content</h3>
        <p>Evaluated clustering approaches and settled on HDBSCAN for the main topic-segmentation pipeline. I also explored alternatives such as BERTopic, Top2Vec, and LDA to understand different ways of identifying themes.</p>
      </article>
      <article class="research-card">
        <p class="research-index">03 · Topic identification</p>
        <h3>Keywords and title generation</h3>
        <p>Experimented with KeyBERT, TextRank, and topic-modelling methods, as well as local language models including Gemma, Phi-3, Qwen, and TinyLLaMA to generate or refine topic labels and titles.</p>
      </article>
      <article class="research-card">
        <p class="research-index">04 · Progress estimation</p>
        <h3>Sequential modelling</h3>
        <p>Explored ways to estimate progress through a conversation, including sequential analysis and LSTM-based modelling. The final pipeline used an LSTM classifier for progress prediction.</p>
      </article>
    </div>
  </section>

  <section class="research-section">
    <div class="section-heading"><h2>Application and implementation</h2></div>
    <p>The research was supported by a full-stack application rather than a collection of isolated notebooks. The web client was built with React and TypeScript, the API with Node.js and Express, and the ML/NLP workflow in Python. The backend handled authentication, transcript uploads, and orchestration of the processing scripts, with MongoDB used for user data.</p>
    <div class="tag-list">
      <span class="tag">Python</span><span class="tag">Sentence Transformers</span><span class="tag">HDBSCAN</span><span class="tag">LSTM</span><span class="tag">KeyBERT</span><span class="tag">BERTopic</span><span class="tag">Top2Vec</span><span class="tag">LDA</span><span class="tag">React</span><span class="tag">TypeScript</span><span class="tag">Express</span><span class="tag">MongoDB</span>
    </div>
    <p class="muted">The main repository contains the application, API server, data-processing scripts, model training code, topic-identification experiments, and supporting project files. It is the single source link for this internship project.</p>
    <a class="card-link" href="https://github.com/random-person-on-internet/Speech-Completition-Prediction" target="_blank" rel="noopener noreferrer">Browse source code and experiments ↗</a>
  </section>
</section>

<section class="content-panel paper-progress">
  <p class="research-meta">Technical writing · In preparation</p>
  <h2>AI-Assisted Specification-Driven Enterprise Code Generation Platform</h2>
  <p>A technical manuscript based on a specification-driven backend code-generation platform developed during my industry experience. The work documents how structured JSON/YAML specifications and Java annotations can be used to generate consistent enterprise CRUD components. The current platform follows a deterministic, rule-based generation workflow.</p>
  <p class="muted">Working title. The manuscript is being prepared and has not been submitted or published.</p>
  <div class="project-actions">
    <a class="button button-primary"
      href="{{ '/assets/files/AI_Assisted_Specification_Driven_Code_Generation_Paper_Draft.pdf' | relative_url }}"
      target="_blank" rel="noopener noreferrer">
      View manuscript draft (PDF) ↗
    </a>

    <a class="button"
      href="{{ '/experience/#specification-driven-code-generation' | relative_url }}">
      See project overview →
    </a>

    <a class="button"
      href="https://github.com/random-person-on-internet/ai-spec-UI"
      target="_blank" rel="noopener noreferrer">
      Specification editor UI ↗
    </a>
</div>
</section>

<section class="research-interests-section">
  <div class="section-heading"><h2>Research interests</h2></div>
  <p class="research-intro">I am interested in applied machine learning and NLP, especially methods for understanding unstructured and sequential data. I also enjoy the engineering side of research: building reproducible pipelines, evaluating alternative approaches, and turning experiments into useful software.</p>
  <div class="tag-list research-interest-tags">
    <span class="tag">Natural Language Processing</span>
    <span class="tag">Language Models</span>
    <span class="tag">Representation Learning</span>
    <span class="tag">Topic Segmentation</span>
    <span class="tag">Sequential Modelling</span>
    <span class="tag">Applied Machine Learning</span>
    <span class="tag">Research Engineering</span>
    <span class="tag">Developer Tools</span>
  </div>
</section>
