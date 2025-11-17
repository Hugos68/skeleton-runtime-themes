<script lang="ts">
    let css = $state('');
</script>

<svelte:head>
    {@html `<style>${css}</style>`}
</svelte:head>

<label>
    Enter theme:
    <textarea class="textarea" value={css} oninput={(e) => (css = e.currentTarget.value)}></textarea>
</label>
