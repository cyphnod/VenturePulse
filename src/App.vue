<template>
  <div class="page-shell">
    <header class="hero">
      <div class="hero-copy">
        <span class="eyebrow">Business Services</span>
        <h1>VenturePulse: Your corporate growth platform</h1>
        <p>
          Discover business categories, trusted partners, and smart tools built for modern organizations.
        </p>
        <div class="hero-actions">
          <button class="button primary">Explore Categories</button>
          <button class="button secondary">Contact Sales</button>
        </div>
      </div>
      <div class="hero-visual">
        <div class="stats-card">
          <p class="stats-label">Featured business categories</p>
          <h2>18+</h2>
          <p>Targets customer experience, finance, technology, operations, and more.</p>
        </div>
      </div>
    </header>

    <section class="section intro">
      <div>
        <h2>Business categories crafted for enterprise demand</h2>
        <p>
          VenturePulse helps corporate teams identify services, vendors, and strategies that align with their large-scale goals.
        </p>
      </div>
    </section>

    <section class="section categories">
      <CategoryCard
        v-for="category in categories"
        :key="category.title"
        :category="category"
      />
    </section>

    <section class="section spotlight">
      <div class="spotlight-copy">
        <h2>Enterprise-ready insights</h2>
        <p>
          Use tailored category guides to evaluate vendors, streamline decision making, and launch initiatives faster.
        </p>
      </div>
      <div class="spotlight-grid">
        <div class="spotlight-item">
          <h3>Strategic Services</h3>
          <p>Finance and advisory support built for large teams and regulated industries.</p>
        </div>
        <div class="spotlight-item">
          <h3>Digital Acceleration</h3>
          <p>Technology, marketing, and operations categories for rapid market adoption.</p>
        </div>
      </div>
    </section>

    <footer class="footer">
      <p>VenturePulse © 2026. Built to connect business leaders with category expertise.</p>
    </footer>
  </div>
</template>

<script>
import CategoryCard from './components/CategoryCard.vue';

export default {
  name: 'App',
  components: {
    CategoryCard,
  },
  data() {
    return {
      categories: [
        {
          title: 'Corporate Finance',
          description: 'Advisory, capital markets, and treasury management for large organizations.',
          accent: 'Finance',
        },
        {
          title: 'Enterprise IT',
          description: 'Managed infrastructure, security, and digital transformation services.',
          accent: 'Technology',
        },
        {
          title: 'People & Culture',
          description: 'Leadership development, talent, and HR systems for modern enterprises.',
          accent: 'Human Resources',
        },
        {
          title: 'Operations Excellence',
          description: 'Supply chain, procurement, and process automation for business scale.',
          accent: 'Operations',
        },
      ],
    };
  },
};
</script>

<style>
:root {
  color-scheme: light;
  font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  color: #0f172a;
  background: #f8fafc;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background: linear-gradient(180deg, #f8fafc 0%, #ffffff 100%);
}

.page-shell {
  max-width: 1200px;
  margin: 0 auto;
  padding: 28px 24px 48px;
}

.hero {
  display: grid;
  gap: 32px;
  grid-template-columns: 1.5fr 1fr;
  align-items: center;
  padding: 48px 0;
}

.eyebrow {
  display: inline-flex;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  color: #2563eb;
  font-size: 0.78rem;
  font-weight: 700;
  margin-bottom: 16px;
}

h1 {
  font-size: clamp(2.5rem, 3vw, 4rem);
  line-height: 1.05;
  margin: 0 0 20px;
}

.hero p,
.spotlight-copy p,
.section p,
.category-description {
  max-width: 680px;
  line-height: 1.75;
  color: #475569;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  margin-top: 30px;
}

.button {
  border: none;
  padding: 14px 22px;
  border-radius: 999px;
  font-weight: 700;
  cursor: pointer;
}

.primary {
  background: #0f172a;
  color: #ffffff;
}

.secondary {
  background: #e2e8f0;
  color: #0f172a;
}

.stats-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 28px;
  padding: 28px;
  box-shadow: 0 24px 80px rgba(15, 23, 42, 0.08);
}

.stats-label {
  text-transform: uppercase;
  font-size: 0.8rem;
  letter-spacing: 0.16em;
  color: #2563eb;
  margin-bottom: 14px;
}

.stats-card h2 {
  font-size: 3.5rem;
  margin: 0 0 14px;
}

.section {
  margin-top: 56px;
}

.section.intro {
  padding: 32px 0;
}

.categories {
  display: grid;
  gap: 24px;
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

.spotlight {
  display: grid;
  gap: 24px;
  grid-template-columns: 1fr 1fr;
  align-items: start;
  margin-top: 48px;
}

.spotlight-grid {
  display: grid;
  gap: 18px;
}

.spotlight-item {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  padding: 28px;
  border-radius: 24px;
}

.footer {
  padding: 34px 0 0;
  color: #64748b;
  font-size: 0.95rem;
}

@media (max-width: 900px) {
  .hero {
    grid-template-columns: 1fr;
  }

  .categories,
  .spotlight {
    grid-template-columns: 1fr;
  }
}
</style>
