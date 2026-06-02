<template>
  <article class="category-card">
    <div class="category-header">
      <span class="category-chip">{{ category.accent }}</span>
      <h3>{{ category.title }}</h3>
    </div>
    <p class="category-description">{{ category.description }}</p>
    <div class="category-footer">
      <button class="button tertiary">View details</button>
    </div>
  </article>
</template>

<script>
export default {
  name: 'CategoryCard',
  props: {
    category: {
      type: Object,
      required: true,
    },
  },
};
</script>

<style scoped>
.category-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 24px;
  padding: 28px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 18px;
}

.category-chip {
  display: inline-flex;
  padding: 6px 12px;
  border-radius: 999px;
  background: #eff6ff;
  color: #1d4ed8;
  font-size: 0.8rem;
  font-weight: 700;
}

.category-card h3 {
  margin: 0;
  font-size: 1.35rem;
}

.category-description {
  margin: 0;
  color: #475569;
  line-height: 1.7;
}

.category-footer {
  margin-top: auto;
}

.button.tertiary {
  background: transparent;
  border: 1px solid #cbd5e1;
  color: #0f172a;
  padding: 12px 18px;
}
</style>
