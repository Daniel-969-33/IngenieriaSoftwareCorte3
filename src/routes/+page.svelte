<script lang="ts">
	import { base } from '$app/paths';
	import { goto } from '$app/navigation';
	import { CharacterBrowser } from '$lib/features/character-browser';
	import type { PageData } from './$types';

	export let data: PageData;

	function updateQuery(value: string) {
		const trimmed = value.trim();
		const params = new URLSearchParams();

		if (trimmed) {
			params.set('q', trimmed);
		}

		const pathname = base || '/';
		const target = params.toString() ? `${pathname}?${params.toString()}` : pathname;
		goto(target, { replaceState: true, noScroll: true });
	}
</script>

<CharacterBrowser data={data} onQueryChange={updateQuery} />
