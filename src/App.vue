<template>
  <main>
    <section class="boxes-container" ref="main">
      <h1>Use the button to toggle a Timeline</h1>
      <div>
        <button @click="toggleTimeline">Toggle Timeline</button>
      </div>
      <div class="box gradient-green">Box 1</div>
      <div class="box gradient-green">Box 2</div>
      <div class="box gradient-green">Box 3</div>
    </section>
  </main>
</template>

<script setup>
import { onMounted, onUnmounted, ref } from 'vue';
import gsap from 'gsap';


const main = ref();
let tl;
let ctx;

gsap.registerEffect({
  name: "fade",
  effect: (targets, config) => {
    return gsap.to(targets, { duration: config.duration, opacity: 0.5 });
  },
  defaults: { duration: 2 }, //defaults get applied to any "config" object passed to the effect
  extendTimeline: true, //now you can call the effect directly on any GSAP timeline to have the result immediately inserted in the position you define (default is sequenced at the end)
});

function toggleTimeline() {
  tl.reversed(!tl.reversed());
}

onMounted(() => {
  ctx = gsap.context((self) => {
    const boxes = gsap.utils.toArray('.box');
    tl = gsap
      .timeline()
      .to(boxes[0], { x: 120, rotation: 360 })
      .to(boxes[1], { x: -120, rotation: -360 }, "<")
      .to(boxes[2], { y: -166 },  "-=0.4")
      .fade(boxes[1], { duration: 1}, "-=0.7")
      .fade(boxes[0], { duration: 1}, "<")

  }, main.value); // <- Scope!
});

onUnmounted(() => {
  ctx.revert(); // <- Easy Cleanup!
});

</script>
