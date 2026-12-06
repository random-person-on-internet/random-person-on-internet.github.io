---
layout: default
title: Experience
permalink: /experience/
eyebrow: Where I've worked
description: Research and industry experience across NLP, machine learning, and backend engineering.
---

<div class="timeline">
  <section class="timeline-item" id="specification-driven-code-generation">
    <p class="timeline-meta">July 2025 – June 2026 · Ahmedabad, India</p>
    <h2>Backend Developer Intern</h2>
    <p><strong>Raapyd</strong></p>
    <ul>
      <li>Developed backend services and REST APIs for an enterprise CMMS application using Java 17, Spring Boot, MySQL, Redis, and Keycloak.</li>
      <li>Designed and implemented a deterministic, specification-driven CRUD code-generation platform. Structured JSON/YAML specifications described domain entities, fields, relationships, and operations, while Java annotations captured generation rules and operation behaviour.</li>
      <li>Built the parsing and generation workflow with Jackson and JavaParser, producing consistent backend artifacts including domain models, DTOs, listing DTOs, repositories, mappers, query components, services, and controllers.</li>
      <li>Applied the generator across five application modules. For the Incident module, it reduced an implementation task that had previously taken approximately two days of manual boilerplate work to near-instant generation once the specification was prepared.</li>
      <li>Worked on feature development, debugging, deployment support, and production issues in the enterprise application.</li>
    </ul>
    <p><strong>Recognition:</strong> Employee of the Quarter.</p>
    <div class="project-reference">
      <h3>Specification editor UI</h3>
      <p>The public repository contains the React-based interface used to create and update the JSON/YAML specifications consumed by the code-generation workflow. It is the specification-authoring UI only; it does not contain the private generator backend or the enterprise application source code.</p>
      <a class="card-link" href="https://github.com/random-person-on-internet/ai-spec-UI" target="_blank" rel="noopener noreferrer">View specification editor UI ↗</a>
    </div>
    <div class="tag-list"><span class="tag">Java 17</span><span class="tag">Spring Boot</span><span class="tag">MySQL</span><span class="tag">Redis</span><span class="tag">Keycloak</span><span class="tag">Gradle</span><span class="tag">Jackson</span><span class="tag">JavaParser</span><span class="tag">JSON / YAML</span></div>
  </section>

  <section class="timeline-item">
    <p class="timeline-meta">May 2025 – July 2025 · Rupnagar, India</p>
    <h2>Research Intern – NLP and Machine Learning</h2>
    <p><strong>Indian Institute of Technology Ropar</strong></p>
    <p class="muted">Project: Speech Completion Prediction</p>
    <ul>
      <li>Worked on an end-to-end system for analysing spoken-conversation transcripts, identifying topic structure, generating topic labels, and estimating how a conversation progresses.</li>
      <li>Built and evaluated a transcript-processing pipeline covering transcript collection and preprocessing, text chunking, sentence-embedding generation, and topic segmentation. The final clustering workflow used Sentence Transformers with HDBSCAN.</li>
      <li>Experimented with topic-modelling and keyword-extraction approaches including BERTopic, Top2Vec, LDA, KeyBERT, and TextRank, alongside local language models such as Gemma, Phi-3, Qwen, and TinyLLaMA for topic-title generation.</li>
      <li>Explored sequential modelling for conversation-progress estimation, with an LSTM-based classifier in the final pipeline.</li>
      <li>Contributed to the project web application, connecting a React/TypeScript frontend and an Express/TypeScript API to the Python NLP pipeline and MongoDB-backed authentication.</li>
    </ul>
    <div class="project-reference">
      <h3>Project resources</h3>
      <p>The main repository brings together the web application, API server, Python preprocessing and modelling code, experiments, and supporting project files.</p>
      <div class="project-actions">
        <a class="card-link" href="https://github.com/random-person-on-internet/Speech-Completition-Prediction" target="_blank" rel="noopener noreferrer">Explore the complete project repository ↗</a>
        <a class="card-link" href="{{ '/assets/files/IIT_Ropar_Project_Report.pdf' | relative_url }}" target="_blank" rel="noopener noreferrer">Read the internship report (PDF) ↗</a>
      </div>
    </div>
    <div class="tag-list"><span class="tag">Python</span><span class="tag">NLP</span><span class="tag">Sentence Transformers</span><span class="tag">HDBSCAN</span><span class="tag">LSTM</span><span class="tag">BERTopic</span><span class="tag">React</span><span class="tag">TypeScript</span><span class="tag">Express</span></div>
  </section>
</div>

<div class="callout" style="margin-top:28px">
  <p><strong>Note on industry work:</strong> Some implementation details and source code from my work at Raapyd are not public. The description above focuses on my responsibilities and the general engineering approach; the linked UI repository is a separate, limited public interface.</p>
</div>
