<script lang="ts">
    import type { HTMLAttributes } from 'svelte/elements';
    import type { Component } from 'svelte';
    import type { LucideIcon } from '@lucide/svelte';

    type Props = HTMLAttributes<HTMLDivElement> & {
        icon?: Component | LucideIcon;
        enlargement?: number;
        variant?: 'default' | 'outline';
        reactive?: boolean;
        top?: number;
        left?: number;
    };

    let {
        icon,
        enlargement = 0,
        variant = 'default',
        reactive = false,
        top = 0,
        left = 0,
        class: className = '',
        children,
        ...restProps
    }: Props = $props();

    const iconSize = '1.1em';
</script>

<div
    class={['badge', variant, { reactive }, className]}
    {...restProps}
>
    {#if icon}
        {@const Icon = icon}
        <div
            class="icon-container"
            style={`
                --icon-size: ${iconSize};
                --icon-top: ${top}px;
                --icon-left: ${left}px;
                --enlargement: ${enlargement}px;
            `}
        >
            <Icon class="icon" aria-hidden="true" />
        </div>
    {/if}

    {@render children?.()}
</div>

<style>
    .badge {
        display: flex;
        align-items: center;
        gap: var(--size-s4);
        padding: var(--size-s5) var(--size-s4);
        border: 1px solid var(--color-primary-500);
        -webkit-box-shadow: 0px 2px 0px 1px rgba(0, 0, 0, 0.1);
        box-shadow: 0px 2px 0px 1px rgba(0, 0, 0, 0.1);
        transition:
            background-color 150ms ease,
            color 150ms ease,
            border-color 150ms ease;
    }

    .badge.reactive {
        cursor: pointer;
    }

    /* Default variant */
    .badge.default {
        background-color: var(--action-primary-default);
        color: var(--text-on-accent);
    }

    .badge.default.reactive:hover {
        background-color: var(--action-primary-hover, color-mix(in srgb, var(--action-primary-default) 85%, white));
        border-color: var(--color-primary-400, var(--action-primary-hover));
    }

    /* Outline variant */
    .badge.outline {
        background-color: transparent;
        color: var(--color-primary-500);
    }

    .badge.outline.reactive:hover {
        background-color: color-mix(in srgb, var(--color-primary-500) 12%, transparent);
        border-color: var(--color-primary-400, var(--color-primary-500));
        color: var(--color-primary-400, var(--color-primary-500));
    }

    .icon-container {
        width: calc(var(--icon-size) + var(--enlargement));
        height: var(--icon-size);
    }

    :global(.icon-container > svg) {
        position: relative;
        top: var(--icon-top);
        left: var(--icon-left);
        width: 100%;
        height: 100%;
        color: currentColor;
    }
</style>
