<script lang="ts">
    import { setLucideProps } from '@lucide/svelte/context';
    import '$lib/styles/tokens.css';
    import '$lib/styles/base.css';

    let { children: } = $props();

    setLucideProps({
        color: 'var(--bg-app)'
    });
</script>

{@render children?.()}
