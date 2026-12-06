---
layout: default
title: Research
permalink: /research/
eyebrow: Research and technical work
description: Research experience, project reports, experiments, and areas of technical interest.
---

<div class="content-panel">
  <h2>Research experience</h2>
  <p><strong>Speech Completion Prediction · IIT Ropar · May–July 2025</strong></p>
  <p>During my research internship at IIT Ropar, I worked on an NLP-based system for analysing conversational transcripts, identifying topics, generating topic titles, and estimating conversation progress. The work involved exploring different approaches to text representation, topic segmentation, sequential modelling, and language-model-assisted topic identification.</p>

  <h3>Methods and approaches</h3>
  <ul>
    <li><strong>Text representations:</strong> Sentence embeddings using Sentence Transformers.</li>
    <li><strong>Topic segmentation:</strong> HDBSCAN, with experiments involving BERTopic, Top2Vec, and LDA.</li>
    <li><strong>Progress prediction:</strong> Sequential modelling using LSTM-based classifiers.</li>
    <li><strong>Topic identification and labelling:</strong> KeyBERT and local language models, including Phi-3 Mini and Qwen.</li>
    <li><strong>Application development:</strong> A web application built using React, TypeScript, Node.js, and Express to support transcript analysis.</li>
  </ul>

  <h3>Project resources</h3>
  <ul>
    <li><a href="/assets/files/IIT_Ropar_Project_Report.pdf" target="_blank" rel="noopener noreferrer">Read the internship project report (PDF) ↗</a></li>
    <li><a href="https://github.com/random-person-on-internet/Speech-Completition-Prediction" target="_blank" rel="noopener noreferrer">View the research repository ↗</a></li>
    <li><a href="https://github.com/random-person-on-internet/completion-meter" target="_blank" rel="noopener noreferrer">Explore the related Completion Meter experiments ↗</a></li>
  </ul>
</div>

<div class="content-panel">
  <h2>Exploratory work: Completion Meter</h2>
  <p>As a related exploration of speech progression estimation, I experimented with a collector-curve-based approach to measure the introduction of new concepts throughout a speech. The pipeline involved extracting entities and noun phrases using spaCy, generating sentence embeddings, clustering transcript segments with KMeans, and training a Random Forest regressor using synthetic progress labels.</p>
  <p>The initial model achieved an R² score of approximately 0.11 and a mean absolute error of approximately 0.21. These results highlighted the limitations of relying on lexical novelty and synthetic progress labels alone to estimate semantic progression.</p>
  <p><a href="https://github.com/random-person-on-internet/completion-meter" target="_blank" rel="noopener noreferrer">View the Completion Meter repository ↗</a></p>
</div>

<div class="content-panel">
  <h2>Research interests</h2>
  <p>My interests lie in applied machine learning and natural language processing, particularly in understanding and modelling unstructured, noisy, and sequential data. I am also interested in representation learning, language models, and the engineering aspects of research, including building reliable data pipelines, experimentation frameworks, and practical machine learning systems.</p>
  <div class="tag-list">
    <span class="tag">Natural Language Processing</span>
    <span class="tag">Language Models</span>
    <span class="tag">Topic Segmentation</span>
    <span class="tag">Representation Learning</span>
    <span class="tag">Applied Machine Learning</span>
    <span class="tag">AI-assisted Developer Tools</span>
  </div>
</div>

<div class="content-panel">
  <h2>Technical writing in progress</h2>
  <p><strong>AI-Assisted Specification-Driven Enterprise Code Generation Platform</strong></p>
  <p>A technical manuscript based on a specification-driven code-generation platform developed during my backend engineering experience. The work explores generating enterprise backend components from structured specifications and Java annotations.</p>
  <p class="muted">Status: In preparation. Not yet submitted or published.</p>
</div>
