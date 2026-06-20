---
layout: default
---

<section class="hero">
  <div class="wrapper">
    <div class="hero-badge">
      <span class="pulse"></span>
      AVAILABLE FOR PROJECTS
    </div>
    <h1>Building the <span class="highlight">Future</span><br>of Technology</h1>
    <p class="hero-subtitle">
      Exploring the frontiers of AI, software engineering, and innovative solutions.
      Turning complex ideas into elegant, scalable systems.
    </p>
    <div class="hero-cta">
      <a href="{{ '/about/' | relative_url }}" class="btn btn-primary">Explore →</a>
      <a href="https://github.com/{{ site.github_username }}" class="btn btn-secondary" target="_blank" rel="noopener">GitHub</a>
    </div>
    <div class="stats-bar">
      <div class="stat-item">
        <div class="stat-number">5+</div>
        <div class="stat-label">Years Exp</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">50+</div>
        <div class="stat-label">Projects</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">∞</div>
        <div class="stat-label">Curiosity</div>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="wrapper">
    <div class="section-header">
      <span class="section-tag">// Expertise</span>
      <h2 class="section-title">Core Competencies</h2>
      <p class="section-desc">Technologies and domains I work with daily</p>
    </div>
    <div class="card-grid">
      <div class="card">
        <div class="card-icon">🤖</div>
        <h3>AI & Machine Learning</h3>
        <p>Building intelligent systems with LLMs, computer vision, and deep learning. From research to production deployment.</p>
        <div class="card-tags">
          <span class="tag">Python</span>
          <span class="tag">PyTorch</span>
          <span class="tag">LLMs</span>
          <span class="tag">RAG</span>
        </div>
      </div>
      <div class="card">
        <div class="card-icon">⚡</div>
        <h3>Full-Stack Development</h3>
        <p>End-to-end application development with modern frameworks and cloud-native architectures.</p>
        <div class="card-tags">
          <span class="tag">React</span>
          <span class="tag">Node.js</span>
          <span class="tag">Rust</span>
          <span class="tag">Go</span>
        </div>
      </div>
      <div class="card">
        <div class="card-icon">🔒</div>
        <h3>Systems & Infrastructure</h3>
        <p>Designing scalable, secure, and high-performance distributed systems and DevOps pipelines.</p>
        <div class="card-tags">
          <span class="tag">Kubernetes</span>
          <span class="tag">AWS</span>
          <span class="tag">Docker</span>
          <span class="tag">Linux</span>
        </div>
      </div>
      <div class="card">
        <div class="card-icon">📱</div>
        <h3>Mobile Development</h3>
        <p>Cross-platform mobile applications with native performance and polished user experiences.</p>
        <div class="card-tags">
          <span class="tag">Kotlin</span>
          <span class="tag">Swift</span>
          <span class="tag">Flutter</span>
          <span class="tag">Compose</span>
        </div>
      </div>
      <div class="card">
        <div class="card-icon">🔗</div>
        <h3>Blockchain & Web3</h3>
        <p>Smart contracts, DeFi protocols, and decentralized application development.</p>
        <div class="card-tags">
          <span class="tag">Solidity</span>
          <span class="tag">Ethereum</span>
          <span class="tag">DeFi</span>
          <span class="tag">NFTs</span>
        </div>
      </div>
      <div class="card">
        <div class="card-icon">🛡️</div>
        <h3>Security & Privacy</h3>
        <p>Application security, penetration testing, and privacy-preserving technologies.</p>
        <div class="card-tags">
          <span class="tag">Cryptography</span>
          <span class="tag">Audit</span>
          <span class="tag">Zero-Knowledge</span>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="wrapper">
    <div class="section-header">
      <span class="section-tag">// Latest</span>
      <h2 class="section-title">Recent Posts</h2>
      <p class="section-desc">Thoughts on technology, engineering, and innovation</p>
    </div>
    <div class="post-list">
      {% for post in site.posts limit:5 %}
      <div class="post-item">
        <span class="post-date">{{ post.date | date: "%b %d, %Y" }}</span>
        <div class="post-info">
          <h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
          <p class="post-excerpt">{{ post.excerpt | strip_html | truncate: 120 }}</p>
        </div>
      </div>
      {% endfor %}
    </div>
  </div>
</section>
