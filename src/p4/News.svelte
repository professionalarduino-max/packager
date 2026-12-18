<script>
  import Section from './Section.svelte';
  const color = '#357e46';
</script>

<style>
  .badge {
    background-color: #a9de6b;
    border-bottom: 2px solid #357e46;
    color: #082515;
    font-weight: 700;
    padding: 2px 7px;
    border-radius: 6px;
  }
  .links {
    margin-top: 6px;
    font-size: 0.9em;
  }
</style>

<Section accent={color}>
  <div>
    <p>
      <span class="badge">JumpBlocks</span>
      Convert JumpBlocks, Dash, TurboWarp, and Scratch projects into standalone HTML, ZIP, or desktop packages.
    </p>
    <p class="links">
      <a href="https://professionalarduino-max.github.io/">← JumpBlocks</a> ·
      <a href="https://professionalarduino-max.github.io/unpackager/">Unpackager</a> ·
      <a href="https://professionalarduino-max.github.io/extensions/">Extensions</a> ·
      <a href="https://professionalarduino-max.github.io/docs/packager/">Docs</a>
    </p>
  </div>
</Section>
