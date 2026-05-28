<script setup>
import { computed, ref } from "vue";
import heroImage from "../assets/restaurant-hero.png";

const menuGroups = [
  {
    key: "dinner",
    label: "晚餐",
    items: [
      {
        name: "花椒清汤鱼",
        description: "透明鱼汤、鲜藤椒、薄切黑鱼片，清亮但有后劲。",
        price: "¥80",
      },
      {
        name: "炭烤乳鸽",
        description: "脆皮、梅子盐、烤葱油，趁热上桌最香。",
        price: "¥118",
      },
      {
        name: "春笋腌笃鲜",
        description: "咸肉、鲜笋、百叶结慢煨，汤色温润，适合两三人分食。",
        price: "¥96",
      },
      {
        name: "砂锅黄牛肉",
        description: "小火收汁，配山椒和芫荽，热气里带一点爽利。",
        price: "¥108",
      },
    ],
  },
  {
    key: "drinks",
    label: "酒水",
    items: [
      {
        name: "桂花米酿",
        description: "低度甜香，适合开餐，也适合慢慢喝。",
        price: "¥38",
      },
      {
        name: "青梅苏打",
        description: "青梅露、气泡水、薄荷，酸甜清爽。",
        price: "¥32",
      },
      {
        name: "冷泡乌龙",
        description: "岩茶香气，回甘清冽，给浓味菜收个尾。",
        price: "¥28",
      },
      {
        name: "小坛黄酒",
        description: "温饮，配热菜，入口柔和。",
        price: "¥68",
      },
    ],
  },
  {
    key: "dessert",
    label: "甜品",
    items: [
      {
        name: "桂花糯米藕",
        description: "糖桂花轻收汁，软糯不腻，饭后刚好一小碟。",
        price: "¥42",
      },
      {
        name: "杏仁豆腐",
        description: "杏仁香、茉莉糖水，轻轻巧巧。",
        price: "¥36",
      },
      {
        name: "黑芝麻冰酪",
        description: "微咸芝麻脆片，冰凉细滑。",
        price: "¥39",
      },
      {
        name: "陈皮红豆沙",
        description: "新会陈皮、慢煮红豆，温热收尾。",
        price: "¥34",
      },
    ],
  },
];

const featuredDishes = [
  {
    tag: "人气",
    name: "花椒清汤鱼",
    description: "藤椒香气、透明鱼汤、嫩滑鱼片，清亮但有后劲。",
    price: "¥80",
  },
  {
    tag: "时令",
    name: "春笋腌笃鲜",
    description: "咸肉、鲜笋和百叶结慢煨，汤色温润，适合两三人分食。",
    price: "¥96",
  },
  {
    tag: "甜口",
    name: "桂花糯米藕",
    description: "藕片软糯，糖桂花轻轻收汁，饭后刚好一小碟。",
    price: "¥42",
  },
];

const activeMenu = ref("dinner");
const bookingSubmitted = ref(false);

const currentItems = computed(() => {
  return menuGroups.find((group) => group.key === activeMenu.value)?.items ?? [];
});

function submitBooking() {
  bookingSubmitted.value = true;
}
</script>

<template>
  <header class="site-header" aria-label="主导航">
    <a class="brand" href="#top" aria-label="青禾小馆首页">
      <span class="brand-mark" aria-hidden="true">禾</span>
      <span>青禾小馆</span>
    </a>
    <nav class="nav-links" aria-label="页面导航">
      <a href="#menu">菜单</a>
      <a href="#story">主厨</a>
      <a href="#booking">订位</a>
    </nav>
    <a class="header-action" href="#booking">预订晚餐</a>
  </header>

  <main id="top">
    <section class="hero" aria-label="青禾小馆首页首屏">
      <img class="hero-image" :src="heroImage" alt="餐桌上的时令菜、热汤和烛光" />
      <div class="hero-shade" aria-hidden="true"></div>
      <div class="hero-image-caption" aria-label="今日提示">
        <span>今晚为你留灯</span>
        <strong>热汤已备好</strong>
      </div>
      <div class="hero-content">
        <p class="eyebrow">时令中式小馆 · 每晚 17:30 开席</p>
        <h1>青禾小馆</h1>
        <p class="hero-copy">
          用当天清晨到店的蔬果、慢炖汤底和炭火香气，给你留一桌温暖、松弛、刚刚好的晚餐。
        </p>
        <div class="hero-actions" aria-label="主要操作">
          <a class="button primary" href="#booking">订一张桌</a>
          <a class="button secondary" href="#menu">看今日菜单</a>
        </div>
      </div>
    </section>

    <section class="quick-info" aria-label="餐厅信息">
      <div>
        <span>地址</span>
        <strong>梧桐路 18 号 · 临街庭院</strong>
      </div>
      <div>
        <span>营业</span>
        <strong>周二至周日 17:30-22:30</strong>
      </div>
      <div>
        <span>招牌</span>
        <strong>花椒清汤鱼 · 桂花糯米藕 · 炭烤乳鸽</strong>
      </div>
    </section>

    <section class="section featured" aria-label="今日推荐">
      <div class="section-heading">
        <p class="eyebrow">今晚推荐</p>
        <h2>把季节端上桌</h2>
      </div>
      <div class="feature-grid">
        <article v-for="dish in featuredDishes" :key="dish.name" class="dish-card">
          <span class="dish-tag">{{ dish.tag }}</span>
          <h3>{{ dish.name }}</h3>
          <p>{{ dish.description }}</p>
          <strong>{{ dish.price }}</strong>
        </article>
      </div>
    </section>

    <section id="menu" class="section menu-section" aria-label="菜单">
      <div class="section-heading">
        <p class="eyebrow">菜单</p>
        <h2>按今晚的胃口来选</h2>
      </div>
      <div class="menu-tabs" role="tablist" aria-label="菜单分类">
        <button
          v-for="group in menuGroups"
          :key="group.key"
          class="tab"
          :class="{ 'is-active': activeMenu === group.key }"
          type="button"
          role="tab"
          :aria-selected="activeMenu === group.key"
          @click="activeMenu = group.key"
        >
          {{ group.label }}
        </button>
      </div>
      <div class="menu-list" aria-live="polite">
        <article v-for="item in currentItems" :key="item.name" class="menu-item">
          <h3>{{ item.name }}</h3>
          <span class="menu-price">{{ item.price }}</span>
          <p>{{ item.description }}</p>
        </article>
      </div>
    </section>

    <section id="story" class="story-band" aria-label="餐厅故事">
      <div class="story-copy">
        <p class="eyebrow">主厨手记</p>
        <h2>好吃的秩序感，来自克制。</h2>
        <p>
          青禾小馆不追求复杂摆盘。我们更在意火候、汤底和一口下去是否舒服：
          鱼片要薄，笋要脆，热菜上桌时香气要先到。
        </p>
      </div>
      <div class="story-stats" aria-label="餐厅亮点">
        <div><strong>24h</strong><span>高汤慢煨</span></div>
        <div><strong>16</strong><span>晚间席位</span></div>
        <div><strong>3km</strong><span>当日采购圈</span></div>
      </div>
    </section>

    <section id="booking" class="section booking-section" aria-label="预订">
      <div class="section-heading">
        <p class="eyebrow">订位</p>
        <h2>留一张今晚的桌</h2>
      </div>
      <form class="booking-form" @submit.prevent="submitBooking">
        <label>
          姓名
          <input type="text" name="name" placeholder="你的姓名" autocomplete="name" required />
        </label>
        <label>
          日期
          <input type="date" name="date" required />
        </label>
        <label>
          人数
          <select name="party">
            <option>2 位</option>
            <option>3-4 位</option>
            <option>5-6 位</option>
            <option>包间咨询</option>
          </select>
        </label>
        <button class="button primary" type="submit" :disabled="bookingSubmitted">
          {{ bookingSubmitted ? "已收到预约" : "发送预约" }}
        </button>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <span>青禾小馆</span>
    <span>电话 021-8800-0618</span>
    <span>晚餐、私宴、节气菜单</span>
  </footer>
</template>
