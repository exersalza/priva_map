<script lang="ts">
	import Borderd from './Borderd.svelte';

	export type ButtonVariant = 'primary' | 'secondary' | 'danger';

	let {
		children,
		type = 'primary',
		className = '',
		classNameInner = '',
		onclick = () => {},
		...rest
	}: { children: any; type?: ButtonVariant; className?: string; classNameInner?: string; onclick: () => void } = $props();
</script>

<Borderd className={className}>
	<button
		class={'flex size-full items-center justify-center px-1 text-white uppercase hover:bg-white hover:text-black ' + classNameInner}
		{onclick}
		{...rest}
	>
		{#if children}
			{@render children()}
		{:else}
			<p>Here should be text</p>
		{/if}
	</button>
</Borderd>
