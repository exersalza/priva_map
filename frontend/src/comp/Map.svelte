<script lang="ts">
	import Borderd from './Borderd.svelte';
	import { Map, TileLayer, Marker, Popup } from 'sveaflet';
	import type { MapOptions, Map as LLMap, LeafletMouseEvent, LatLng } from 'leaflet';
	import { DEFAULT_PLACEMENT } from './ContextMenu.svelte';
	import { getContext, onMount, setContext } from 'svelte';
	import Button from './Button.svelte';
	import { Icon } from '@steeze-ui/svelte-icon';
	import { MapPin } from '@steeze-ui/heroicons';

	let { coords = $bindable({ home: [53.580013, 10.04076] }), mapInstance = $bindable() }: {mapInstance: LLMap} = $props();

	const registerContextMenu = getContext<{ update: (buttons: any) => void }>('registerContextMenu');

	onMount(() => {
		registerContextMenu.update([
			{ text: 'Save Coords', f: saveCoords },
			{ text: 'Set Home', f: setHome }
		]);
	});

	let mapOptions: MapOptions = {
		center: coords.home,
		zoom: 18,
		maxZoom: 18,
		minZoom: 12,
		attributionControl: false
	};

	let lastCoords: LatLng;

	let context = $state({ ...DEFAULT_PLACEMENT, show: false });

	/** utility func to hide the context menu */
	function hideCM() {
		context = { ...context, show: false };
	}

	function saveCoords() {
		console.log(lastCoords);
		hideCM();
	}

	function setHome() {
		hideCM();
	}

	function moveToCurrentPhysicalLocation(): void {
		navigator.geolocation.getCurrentPosition(
			(pos) => {
				mapInstance.flyTo([ pos.coords.latitude, pos.coords.longitude ], 18);
			},
			(err) => {}
		);
	}

	$effect(() => {
		if (!mapInstance) return;

		mapInstance.on('contextmenu', (e: LeafletMouseEvent) => {
			lastCoords = e.latlng;

			console.log(`Right-clicked at: Lat ${lastCoords.lat}, Lng ${lastCoords.lng}`);
		});
	});
</script>

<Borderd className="flex-1 min-h-0 w-full h-full" id="map-wrapper">
	<Map options={mapOptions} bind:instance={mapInstance}>
		<TileLayer url={'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png'} />
	</Map>

	<Button
		className="absolute bottom-15 right-10 z-[9999] bg-black!"
		classNameInner="py-1"
		onclick={moveToCurrentPhysicalLocation}
		><Icon src={MapPin} theme="solid" size="24px" />
	</Button>
</Borderd>

<!--
<style>
  :global(.leaflet-tile-pane) {
    filter: brightness(0.7) invert(1) contrast(2) hue-rotate(200deg) saturate(0.6);
  }
</style> -->

<!--
dark mode, but looks kinda trash
-->
