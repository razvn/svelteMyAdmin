<script lang="ts">
	import { useI18n } from '#lib/i18n/index.ts';
	import { resolve } from '$app/paths';
	import { bare } from '#lib/nav/paths.ts';
	import { goto } from '$app/navigation';
	import Database from '@lucide/svelte/icons/database';
	import Eye from '@lucide/svelte/icons/eye';
	import LayoutList from '@lucide/svelte/icons/layout-list';
	import Table2 from '@lucide/svelte/icons/table-2';
	import * as Command from '#lib/components/ui/command/index.ts';
	import { dbHref, tableHref, type NavConfig } from '#lib/nav/config.ts';
	import { rankItems, type PaletteItem, type PaletteKind } from '#lib/nav/palette.ts';
	import { dbTabs, serverTabs, tabHref, tableTabs } from '#lib/nav/tabs.ts';
	import type { NavState } from './nav-state.svelte.ts';

	const { t } = useI18n();

	interface Props {
		open: boolean;
		databases: string[];
		nav: NavConfig;
		navState: NavState;
		currentDb?: string;
		currentTable?: string;
		currentTableType?: 'table' | 'view';
	}

	let {
		open = $bindable(false),
		databases,
		nav,
		navState,
		currentDb,
		currentTable,
		currentTableType = 'table'
	}: Props = $props();

	let query = $state('');

	const items = $derived.by((): PaletteItem[] => {
		const out: PaletteItem[] = [];
		// Tabs of the current context first (most likely target), then the rest.
		if (currentDb && currentTable) {
			for (const tab of tableTabs({ isView: currentTableType === 'view' })) {
				out.push({
					id: `tab:table:${tab.id}`,
					kind: 'tab',
					label: t(tab.label),
					description: t('Table {name}', { name: currentTable }),
					href: tabHref('table', { db: currentDb, table: currentTable }, tab.path)
				});
			}
		}
		if (currentDb) {
			for (const tab of dbTabs()) {
				out.push({
					id: `tab:db:${tab.id}`,
					kind: 'tab',
					label: t(tab.label),
					description: t('Database {name}', { name: currentDb }),
					href: tabHref('db', { db: currentDb }, tab.path)
				});
			}
		}
		for (const tab of serverTabs({ binlog: true })) {
			out.push({
				id: `tab:server:${tab.id}`,
				kind: 'tab',
				label: t(tab.label),
				description: t('Server'),
				href: tabHref('server', {}, tab.path)
			});
		}
		for (const db of databases) {
			out.push({
				id: `db:${db}`,
				kind: 'database',
				label: db,
				description: t('Database'),
				href: dbHref(nav, db)
			});
		}
		for (const [db, children] of Object.entries(navState.children)) {
			for (const tbl of children.tables) {
				out.push({
					id: `table:${db}.${tbl}`,
					kind: 'table',
					label: tbl,
					description: t('Table in {db}', { db }),
					href: tableHref(nav, db, tbl)
				});
			}
			for (const v of children.views) {
				out.push({
					id: `view:${db}.${v}`,
					kind: 'view',
					label: v,
					description: t('View in {db}', { db }),
					href: tableHref(nav, db, v)
				});
			}
		}
		return out;
	});

	const results = $derived(rankItems(items, query, 40));

	const ICONS: Record<PaletteKind, typeof Database> = {
		database: Database,
		table: Table2,
		view: Eye,
		tab: LayoutList,
		page: LayoutList
	};

	function choose(href: string) {
		open = false;
		query = '';
		void goto(resolve(bare(href)));
	}

	function onkeydown(event: KeyboardEvent) {
		if (event.key.toLowerCase() === 'k' && (event.ctrlKey || event.metaKey) && !event.altKey) {
			event.preventDefault();
			open = !open;
		}
	}
</script>

<svelte:window {onkeydown} />

<Command.Dialog
	bind:open
	shouldFilter={false}
	title={t('Command palette')}
	description={t('Jump to a database, table or page')}
>
	<Command.Input placeholder={t('Jump to a database, table or page...')} bind:value={query} />
	<Command.List>
		<Command.Empty>{t('No results found.')}</Command.Empty>
		{#each results as item (item.id)}
			{const Icon = $derived(ICONS[item.kind])}
			<Command.Item value={item.id} onSelect={() => choose(item.href)}>
				<Icon />
				<span>{item.label}</span>
				{#if item.description}
					<span class="ms-auto text-xs text-muted-foreground">{item.description}</span>
				{/if}
			</Command.Item>
		{/each}
	</Command.List>
</Command.Dialog>
