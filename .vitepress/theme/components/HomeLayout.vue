<script setup lang="ts">
import DefaultTheme from 'vitepress/theme';
import AnalyticsConsent from './AnalyticsConsent.vue';
import TypewriterRotator from './TypewriterRotator.vue';

const { Layout } = DefaultTheme;

const phrases = [
  '按账号分页获取公众号文章、X 推文和长文',
  '用 Feed Key 调用 API，获取结构化 JSON',
  '把新内容同步到监测看板或 AI 知识库',
  '也可以在 RSS 阅读器里跟踪更新',
];
</script>

<template>
  <Layout>
    <template #home-hero-actions-after>
      <div class="typewriter-hero">
        <TypewriterRotator :phrases="phrases" />
      </div>
    </template>
    <template #layout-bottom><AnalyticsConsent /></template>
  </Layout>
</template>

<style scoped>
.typewriter-hero {
  margin-top: 1.5rem;
  font-size: 1.05rem;
  line-height: 1.6;
  color: var(--vp-c-text-2);
  min-height: 2em;
  text-align: center;
}

@media (min-width: 960px) {
  .typewriter-hero {
    font-size: 1.2rem;
    text-align: left;
  }
}
</style>
