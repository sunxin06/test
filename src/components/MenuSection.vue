<script setup>
const dishes = [
  { name: '山野炭烤拼盘', description: '炭火慢烤 · 当季根茎蔬菜', price: 88, image: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=850&q=80', alt: '炭烤时蔬与慢烤肉排' },
  { name: '手作乡野烤饼', description: '每日现揉 · 香草番茄', price: 58, image: 'https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=850&q=80', alt: '自制薄底烤饼' },
  { name: '春日暖心汤面', description: '慢熬高汤 · 山野菌菇', price: 48, image: 'https://images.unsplash.com/photo-1569718212165-3a8278d5f624?auto=format&fit=crop&w=850&q=80', alt: '暖心时蔬汤面' }
]
</script>
<template>
<section class="wrap section" id="menu"><div class="section-head"><div><div class="section-kicker">SEASONAL FAVORITES</div><h2 class="section-title">本店特色</h2></div><p class="section-sub">从田间到灶头，顺着时令选好食材。<br>每一道，都是当下最好的味道。</p></div>
      <div class="dishes">
        <article v-for="dish in dishes" :key="dish.name" class="dish">
          <div class="dish-img" role="img" :aria-label="dish.alt" :style="{ backgroundImage: 'url(' + dish.image + ')' }"></div>
          <div class="dish-meta">
            <div><div class="dish-name">{{ dish.name }}</div><div class="dish-desc">{{ dish.description }}</div></div>
            <div class="dish-price">¥ {{ dish.price }}</div>
          </div>
        </article>
      </div>
    </section>
</template>
