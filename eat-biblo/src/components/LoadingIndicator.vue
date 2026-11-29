<template>
  <!-- shown while the data is fetched from the wikibase: a sliding bar and a line of text that loops -->
  <div class="loading" :class="{'is-inline': inline}" role="status" :aria-label="failed ? failedText : 'Loading data'">
    <div class="loading-failed" v-if="failed">{{ failedText }}</div>
    <template v-else>
      <span class="loading-bar" aria-hidden="true"></span>
      <span class="loading-text" aria-hidden="true" :key="step">{{ messages[step] }}&hellip;</span>
    </template>
  </div>
</template>

<script>
export default {
  name: 'LoadingIndicator',
  props: {
    // the lines the text loops through, in order
    messages: {
      type: Array,
      default: function(){
        return [
          'Loading data',
          'Asking the Semantic Lab wikibase',
          'Gathering references, authors and dates',
          'Linking press articles and their summaries',
          'Collecting the citations of the six studies',
        ]
      }
    },
    // the load gave up: say so and stop moving
    failed: { type: Boolean, default: false },
    failedText: { type: String, default: 'The data could not be loaded. Reload the page to try again.' },
    // a small one for use inside a page
    inline: { type: Boolean, default: false },
  },
  data() {
    return { step: 0, timer: null }
  },
  mounted: function(){
    if (this.messages.length>1){
      // the same length as the fade in the stylesheet below
      this.timer = window.setInterval(()=>{ this.step = (this.step + 1) % this.messages.length }, 2400)
    }
  },
  beforeDestroy: function(){
    if (this.timer){ window.clearInterval(this.timer) }
  }
}
</script>

<style>
.loading {
  padding: 4em 1em;
  text-align: center;
  color: #4a4a4a;
}
.loading-bar {
  display: block;
  position: relative;
  overflow: hidden;
  width: 16em;
  max-width: 70%;
  height: 4px;
  margin: 0 auto 1em auto;
  border-radius: 2px;
  background-color: #e8e8e8;
}
.loading-bar::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 40%;
  height: 100%;
  border-radius: 2px;
  background-color: #363636;
  animation: loading-slide 1.4s ease-in-out infinite;
}
.loading-text {
  display: inline-block;
  animation: loading-fade 2.4s ease-in-out both;
}
.loading-failed {
  color: #a3243b;
}
.loading.is-inline {
  padding: 0.25em 0;
  text-align: left;
  font-size: 0.9em;
}
.loading.is-inline .loading-bar {
  width: 8em;
  margin: 0 0 0.5em 0;
}
@keyframes loading-slide {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(250%); }
}
@keyframes loading-fade {
  0% { opacity: 0; }
  12% { opacity: 1; }
  88% { opacity: 1; }
  100% { opacity: 0; }
}
/* no movement for readers who ask for none: the text still changes */
@media (prefers-reduced-motion: reduce) {
  .loading-bar::after { animation: none; width: 100%; opacity: 0.35; }
  .loading-text { animation: none; }
}
</style>
