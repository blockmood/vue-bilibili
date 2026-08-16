<template>
  <div class="play">
    <video class="video" ref="video" :src="src" controls autoplay preload="auto" webkit-playsinline="webkit-playsinline" playsinline="playsinline" x5-video-player-type="h5" controlsList="nodownload"></video>
  </div>
</template>
<script>
export default {
  data() { return { src: '' } }
}
</script>
