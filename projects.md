---
layout: default
title: Projects
permalink: /projects/
eyebrow: Selected work

description: A curated selection of research, engineering, and personal projects. For more experiments, visit my GitHub profile.
---

<div class="card-grid">
  <article class="card">
    <p class="card-meta">Research project · NLP · IIT Ropar</p>
    <h3>Speech Completion Prediction</h3>
    <p>An NLP project exploring conversational transcript analysis, topic segmentation, and prediction of conversation progress. The work used sentence embeddings, HDBSCAN, and LSTM-based modelling, alongside experiments with topic-modelling and keyword-extraction approaches.</p>
    <div class="tag-list"><span class="tag">Python</span><span class="tag">NLP</span><span class="tag">HDBSCAN</span><span class="tag">LSTM</span><span class="tag">Sentence Embeddings</span></div>
    <a class="card-link" href="https://github.com/random-person-on-internet/Speech-Completition-Prediction" target="_blank" rel="noopener noreferrer">Research repository ↗</a><br>
    <a class="card-link" href="https://github.com/random-person-on-internet/completion-meter" target="_blank" rel="noopener noreferrer">Transcript application ↗</a>
  </article>

  <article class="card">
    <p class="card-meta">Industry project · Backend engineering</p>
    <h3>Specification-Driven Enterprise Code Generation</h3>
    <p>Built a deterministic code-generation platform that translates structured domain specifications and Java annotations into backend application components. The platform was used across multiple modules of an enterprise CMMS application.</p>
    <div class="tag-list"><span class="tag">Java</span><span class="tag">Spring Boot</span><span class="tag">JSON / YAML</span><span class="tag">JavaParser</span><span class="tag">Jackson</span></div>
    <p class="muted">Developed at Raapyd. Source code and internal implementation details are not publicly available.</p>
  </article>

  <article class="card">
    <p class="card-meta">Personal project · In progress</p>
    <h3>2D Metaverse</h3>
    <p>An in-progress multiplayer virtual-world prototype. The current codebase includes user authentication, room models and APIs, room membership, and a React/TypeScript client connected to an Express and Socket.IO backend. The broader world map, player movement, and in-room interactions remain part of the roadmap.</p>
    <div class="tag-list"><span class="tag">React</span><span class="tag">TypeScript</span><span class="tag">Express</span><span class="tag">Socket.IO</span><span class="tag">PostgreSQL</span><span class="tag">Prisma</span><span class="tag">JWT</span></div>
    <a class="card-link" href="https://github.com/random-person-on-internet/2d-metaverse" target="_blank" rel="noopener noreferrer">View repository ↗</a>
  </article>

  <article class="card">
    <p class="card-meta">Hackathon project · Computer vision</p>
    <h3>SmartAnalysis</h3>
    <p>A web application for gait and posture analysis. It combines MediaPipe and OpenCV with Python processing scripts, a React frontend, and Appwrite authentication and storage.</p>
    <div class="tag-list"><span class="tag">React</span><span class="tag">Node.js</span><span class="tag">Python</span><span class="tag">MediaPipe</span><span class="tag">OpenCV</span><span class="tag">Appwrite</span></div>
    <a class="card-link" href="https://github.com/random-person-on-internet/SmartAnalysis" target="_blank" rel="noopener noreferrer">View repository ↗</a>
  </article>
</div>

<div class="section">
  <div class="section-heading"><h2>Related research experiment</h2></div>
  <article class="card">
    <p class="card-meta">Exploratory ML · Speech analytics</p>
    <h3>Completion Meter using Collector Curves and Clustering</h3>
    <p>Explored whether the progression of a speech could be estimated by tracking newly introduced concepts over time. The pipeline included spaCy entity and noun-phrase extraction, collector-curve generation, sentence-transformer embeddings, KMeans clustering, and Random Forest regression.</p>
    <p class="muted">The initial regression approach had limited predictive performance (reported R² around 0.11). The experiment helped identify the limitations of synthetic progress labels and motivated more topic-aware approaches.</p>
    <div class="tag-list"><span class="tag">Python</span><span class="tag">spaCy</span><span class="tag">Sentence Transformers</span><span class="tag">KMeans</span><span class="tag">scikit-learn</span></div>
    <a class="card-link" href="https://github.com/random-person-on-internet/completion-meter" target="_blank" rel="noopener noreferrer">View repository ↗</a>
  </article>
  <p class="muted">Other small practice and coursework repositories are intentionally not featured here. <a href="https://github.com/random-person-on-internet" target="_blank" rel="noopener noreferrer">Browse all public repositories ↗</a></p>
</div>
