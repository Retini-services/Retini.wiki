# Plugin System

Retini includes a built-in plugin system that allows developers to extend the application with independent pieces of functionality.

Plugins can:

* Run when the application starts
* Run globally across the application
* Run on specific routes
* Run on groups of routes using wildcards
* Register multiple Svelte components
* Mount Svelte components into the application
* Pass props to components
* Access other plugins
* Clean up resources when they are destroyed

The plugin system is designed around three core pieces:

```text
Plugin
   ↓
Plugin Registry
   ↓
Plugin Runtime
```

The **Plugin Loader** automatically discovers plugins and registers them with the registry.

---

# Architecture

```text
src/
└── lib/
    └── plugins/
        ├── core/
        │   ├── types.ts
        │   ├── registry.ts
        │   ├── loader.ts
        │   ├── runtime.ts
        │   └── ui.ts
        │
        ├── plugins/
        │   ├── example/
        │   │   ├── index.ts
        │   │   └── components/
        │   │       ├── Panel.svelte
        │   │       └── Settings.svelte
        │   │
        │   └── another-plugin/
        │       └── index.ts
        │
        └── index.ts
```

## Core

The `core/` directory contains the plugin system itself.

### `types.ts`

Contains the TypeScript definitions for plugins, targets, components, the plugin context, and the plugin UI API.

### `registry.ts`

Stores registered plugins and provides functions for finding plugins that apply to a particular route.

### `loader.ts`

Automatically discovers plugins using Vite's `import.meta.glob()`.

### `runtime.ts`

Controls plugin execution and lifecycle.

### `ui.ts`

Provides the API plugins use to mount Svelte components.

---

# Creating a Plugin

Plugins are stored in:

```text
src/lib/plugins/plugins/
```

Each plugin should have its own directory.

For example:

```text
src/lib/plugins/plugins/my-plugin/
└── index.ts
```

A basic plugin looks like:

```ts
import type { Plugin } from '$lib/plugins';

const plugin = {
	id: 'my-plugin',
	name: 'My Plugin',
	version: '1.0.0',

	targets: [
		{
			type: 'startup'
		}
	],

	setup() {
		console.log('My Plugin loaded!');
	}
} satisfies Plugin;

export default plugin;
```

Plugins must be exported as the default export:

```ts
export default plugin;
```

The plugin loader automatically discovers the file.

You do not need to manually import or register the plugin.

---

# Plugin Properties

Every plugin contains:

```ts
interface Plugin {
	id: string;
	name: string;
	version: string;
	targets: PluginTarget[];
	components?: PluginComponent[];

	setup: (context: PluginContext) => void | PluginInstance;
}
```

## `id`

A unique identifier for the plugin.

```ts
id: 'my-plugin'
```

The ID should be unique across the application.

Recommended format:

```text
my-plugin
dark-mode
proxy-tools
game-enhancer
```

Avoid generic IDs such as:

```text
plugin
test
thing
example
```

---

# `name`

The human-readable name of the plugin.

```ts
name: 'My Plugin'
```

This is intended for displaying the plugin in a plugin manager, settings page, logs, or other UI.

---

# `version`

The plugin's version.

```ts
version: '1.0.0'
```

Semantic versioning is recommended:

```text
MAJOR.MINOR.PATCH
```

Examples:

```text
1.0.0
1.1.0
1.1.1
2.0.0
```

---

# Plugin Targets

The `targets` property controls where the plugin executes.

```ts
targets: [
	{
		type: 'startup'
	}
]
```

There are currently three target types:

* `startup`
* `layout`
* `route`

A plugin can have multiple targets.

```ts
targets: [
	{ type: 'startup' },
	{ type: 'layout' },
	{ type: 'route', path: '/settings' }
]
```

---

# Startup Target

A startup plugin uses:

```ts
{
	type: 'startup'
}
```

Example:

```ts
targets: [
	{
		type: 'startup'
	}
]
```

Startup plugins execute once when the plugin runtime starts.

Startup plugins are useful for:

* Initialization
* Registering services
* Loading configuration
* Creating global state
* Setting up integrations
* Registering event handlers

Example:

```ts
const plugin = {
	id: 'initializer',
	name: 'Initializer',
	version: '1.0.0',

	targets: [
		{
			type: 'startup'
		}
	],

	setup() {
		console.log('Initializer started.');
	}
};

export default plugin;
```

---

# Layout Target

A layout plugin uses:

```ts
{
	type: 'layout'
}
```

Example:

```ts
targets: [
	{
		type: 'layout'
	}
]
```

Layout plugins are global.

They are started when the application initializes and remain active while the application is running.

Layout plugins are useful for:

* Global keyboard shortcuts
* Global UI
* Global event listeners
* Notifications
* Floating controls
* Application-wide functionality

Example:

```ts
const plugin = {
	id: 'global-shortcuts',
	name: 'Global Shortcuts',
	version: '1.0.0',

	targets: [
		{
			type: 'layout'
		}
	],

	setup() {
		const handleKeyDown = (event: KeyboardEvent) => {
			if (event.key === 'F2') {
				console.log('F2 pressed.');
			}
		};

		window.addEventListener('keydown', handleKeyDown);

		return {
			destroy() {
				window.removeEventListener(
					'keydown',
					handleKeyDown
				);
			}
		};
	}
};

export default plugin;
```

---

# Route Target

Route plugins execute when the user navigates to a matching route.

Example:

```ts
targets: [
	{
		type: 'route',
		path: '/settings'
	}
]
```

This plugin executes on:

```text
/settings
```

It does not execute on:

```text
/
/proxy
/games
/about
```

Route plugins are useful when functionality is only required by a specific part of the application.

---

# Wildcard Routes

Route targets support wildcard paths.

Use:

```ts
{
	type: 'route',
	path: '/games/*'
}
```

This matches:

```text
/games
/games/slope
/games/minecraft
/games/foo
/games/foo/bar
```

It does not match:

```text
/settings
/proxy
/about
```

Wildcards are useful when an entire section of the application should use the plugin.

---

# Multiple Routes

A plugin can target multiple routes.

```ts
targets: [
	{
		type: 'route',
		path: '/settings'
	},
	{
		type: 'route',
		path: '/profile'
	},
	{
		type: 'route',
		path: '/account'
	}
]
```

The plugin will execute on all three routes.

---

# Combining Targets

A plugin can combine startup, layout, and route targets.

```ts
targets: [
	{
		type: 'startup'
	},
	{
		type: 'layout'
	},
	{
		type: 'route',
		path: '/games/*'
	}
]
```

This allows a plugin to have different scopes of functionality.

---

# Plugin Components

Plugins can contain multiple Svelte components.

The recommended plugin structure is:

```text
src/lib/plugins/plugins/my-plugin/
├── index.ts
└── components/
	├── Panel.svelte
	├── Settings.svelte
	└── Button.svelte
```

Components should normally be stored in the plugin's `components/` directory.

This is the standard convention for plugin components.

---

# Components Outside `components/`

The `components/` directory is a convention rather than a restriction.

A plugin can store components somewhere else if needed:

```text
src/lib/plugins/plugins/my-plugin/
├── index.ts
├── components/
│	└── Panel.svelte
└── advanced/
	└── AdvancedPanel.svelte
```

The plugin can import the component normally:

```ts
import AdvancedPanel from './advanced/AdvancedPanel.svelte';
```

and register it:

```ts
components: [
	{
		name: 'AdvancedPanel',
		component: AdvancedPanel,
		path: './advanced/AdvancedPanel.svelte'
	}
]
```

---

# Registering Components

Plugins can register multiple components using the `components` property.

```ts
import Panel from './components/Panel.svelte';
import Settings from './components/Settings.svelte';
import Button from './components/Button.svelte';

const plugin = {
	id: 'my-plugin',
	name: 'My Plugin',
	version: '1.0.0',

	targets: [
		{
			type: 'layout'
		}
	],

	components: [
		{
			name: 'Panel',
			component: Panel
		},
		{
			name: 'Settings',
			component: Settings
		},
		{
			name: 'Button',
			component: Button
		}
	],

	setup({ ui }) {
		// Plugin code
	}
};

export default plugin;
```

There is no fixed limit on how many components a plugin can register.

---

# Component Names

Component names identify components within a plugin.

For example:

```ts
components: [
	{
		name: 'Panel',
		component: Panel
	},
	{
		name: 'Settings',
		component: Settings
	}
]
```

They can then be mounted using:

```ts
ui.mountComponent('Panel');
```

or:

```ts
ui.mountComponent('Settings');
```

Component names only need to be unique within the plugin.

Two different plugins can both have a component called `Panel`.

For example:

```text
my-plugin/Panel
other-plugin/Panel
```

---

# Component Paths

Components can optionally define a `path`.

```ts
{
	name: 'Panel',
	component: Panel,
	path: './components/Panel.svelte'
}
```

The path is metadata describing where the component is located.

It does not perform the import.

The component still needs to be imported normally:

```ts
import Panel from './components/Panel.svelte';
```

The recommended structure is:

```text
my-plugin/
├── index.ts
└── components/
	└── Panel.svelte
```

---

# Plugin UI API

The plugin context contains a `ui` object.

```ts
setup({ ui }) {
	// UI API
}
```

The UI API currently provides:

```ts
ui.mount()
ui.mountComponent()
```

---

# Mounting a Component

A registered component can be mounted with:

```ts
ui.mountComponent('Panel');
```

By default, the component is mounted into:

```text
document.body
```

A target can be specified:

```ts
ui.mountComponent('Panel', {
	target: '#plugin-container'
});
```

A DOM element can also be used:

```ts
const container = document.querySelector(
	'#plugin-container'
);

if (container) {
	ui.mountComponent('Panel', {
		target: container
	});
}
```

---

# Passing Component Props

Props can be passed when mounting:

```ts
ui.mountComponent('Panel', {
	target: '#plugin-container',

	props: {
		title: 'Hello',
		enabled: true
	}
});
```

The component receives them through Svelte 5's `$props()`:

```svelte
<script lang="ts">
	let {
		title,
		enabled
	} = $props<{
		title: string;
		enabled: boolean;
	}>();
</script>

<h2>{title}</h2>

<p>
	Enabled: {enabled}
</p>
```

---

# Mounting Multiple Components

A plugin can mount any number of components.

```ts
setup({ ui }) {
	const panel = ui.mountComponent('Panel', {
		target: '#panel'
	});

	const settings = ui.mountComponent('Settings', {
		target: '#settings'
	});

	const button = ui.mountComponent('Button', {
		target: '#buttons'
	});

	return {
		destroy() {
			panel?.destroy();
			settings?.destroy();
			button?.destroy();
		}
	};
}
```

The same component can also be mounted multiple times:

```ts
const first = ui.mountComponent('Panel', {
	target: '#first'
});

const second = ui.mountComponent('Panel', {
	target: '#second'
});
```

Each call creates an independent Svelte component instance.

---

# Direct Component Mounting

Components do not have to be registered.

A plugin can directly mount an imported Svelte component:

```ts
import MyComponent from './components/MyComponent.svelte';

setup({ ui }) {
	const instance = ui.mount(MyComponent, {
		target: '#container'
	});

	return {
		destroy() {
			instance.destroy();
		}
	};
}
```

Use registered components when the component is part of the plugin's reusable component collection.

Use direct mounting for private or internal components.

---

# Component Cleanup

Every component mount returns a destroy function.

```ts
const panel = ui.mountComponent('Panel');

panel?.destroy();
```

Plugins should normally clean up mounted components in their `destroy()` function:

```ts
setup({ ui }) {
	const panel = ui.mountComponent('Panel');

	return {
		destroy() {
			panel?.destroy();
		}
	};
}
```

This is especially important for route plugins.

When the user leaves a route, the plugin runtime destroys the route plugins and their resources.

---

# Plugin Context

The `setup()` function receives a `PluginContext`.

```ts
setup(context) {
	console.log(context);
}
```

The context contains:

```ts
interface PluginContext {
	route: string;
	browser: boolean;

	getPlugin<T = Plugin>(
		id: string
	): T | undefined;

	ui: PluginUI;
}
```

---

# `context.route`

The current route.

Example:

```ts
setup(context) {
	console.log(context.route);
}
```

For a route plugin:

```text
/settings
```

For layout plugins:

```text
*
```

For startup plugins, the route is empty.

---

# `context.browser`

Indicates that the plugin is executing in the browser.

```ts
setup(context) {
	if (!context.browser) {
		return;
	}

	window.addEventListener(
		'keydown',
		handleKeyDown
	);
}
```

Use this before accessing browser-only APIs.

---

# `context.getPlugin()`

Plugins can access other registered plugins.

```ts
setup(context) {
	const otherPlugin =
		context.getPlugin('other-plugin');

	console.log(otherPlugin);
}
```

This allows plugins to integrate with one another.

Plugins should avoid creating hard dependencies on other plugins unless that dependency is explicitly documented.

---

# Plugin Lifecycle

The plugin lifecycle is:

```text
Application starts
        │
        ▼
Plugin Loader
        │
        ▼
Discover Plugins
        │
        ▼
Plugin Registry
        │
        ▼
Startup Plugins
        │
        ▼
Layout Plugins
        │
        ▼
User Navigates
        │
        ▼
Route Matching
        │
        ▼
Route Plugins
        │
        ▼
setup()
        │
        ▼
User Leaves Route
        │
        ▼
destroy()
```

---

# Plugin Setup

The `setup()` function is called when a plugin becomes active.

```ts
setup(context) {
	console.log('Plugin started!');
}
```

It can optionally return a plugin instance:

```ts
setup() {
	return {
		destroy() {
			console.log('Plugin destroyed!');
		}
	};
}
```

---

# Plugin Cleanup

Plugins should clean up everything they create.

This includes:

* Event listeners
* Timers
* Intervals
* Observers
* DOM elements
* Svelte component instances
* Subscriptions
* Other resources

Example:

```ts
setup() {
	const handler = () => {
		console.log('Clicked');
	};

	window.addEventListener(
		'click',
		handler
	);

	return {
		destroy() {
			window.removeEventListener(
				'click',
				handler
			);
		}
	};
}
```

Failure to clean up resources can result in memory leaks or duplicated functionality.

---

# Route Plugin Lifecycle

Suppose a plugin targets:

```ts
targets: [
	{
		type: 'route',
		path: '/proxy'
	}
]
```

When the user navigates to:

```text
/proxy
```

the plugin's `setup()` function executes.

When the user leaves:

```text
/proxy
```

the plugin's `destroy()` function executes.

If the user returns to `/proxy`, the plugin is initialized again.

Therefore, route plugins should be written so they can safely initialize and destroy themselves multiple times.

---

# Plugin Registry

The registry maintains all loaded plugins.

Plugins are registered automatically by the loader.

The registry provides:

```ts
pluginRegistry.register(plugin);
```

```ts
pluginRegistry.unregister('my-plugin');
```

```ts
pluginRegistry.get('my-plugin');
```

```ts
pluginRegistry.getAll();
```

Route-specific lookup:

```ts
pluginRegistry.getRoutePlugins('/proxy');
```

Layout plugins:

```ts
pluginRegistry.getLayoutPlugins();
```

Startup plugins:

```ts
pluginRegistry.getStartupPlugins();
```

---

# Plugin Loader

The plugin loader automatically discovers plugins using Vite's `import.meta.glob()`.

Conceptually:

```ts
const pluginModules = import.meta.glob(
	'../plugins/*/index.ts',
	{
		eager: true
	}
);
```

This means creating:

```text
src/lib/plugins/plugins/my-plugin/index.ts
```

is enough for the plugin to be discovered.

No manual registration is required.

---

# Plugin Runtime

The plugin runtime controls execution.

Start the runtime:

```ts
await pluginRuntime.start();
```

Run route plugins:

```ts
await pluginRuntime.runRoute('/proxy');
```

Destroy route plugins:

```ts
await pluginRuntime.destroyRoutePlugins();
```

Destroy the entire plugin system:

```ts
await pluginRuntime.destroy();
```

The application's root layout initializes the runtime:

```svelte
<script lang="ts">
	import { onMount } from 'svelte';
	import { afterNavigate } from '$app/navigation';
	import { pluginRuntime } from '$lib/plugins';

	onMount(async () => {
		await pluginRuntime.start();
	});

	afterNavigate(async ({ to }) => {
		const pathname =
			to?.url.pathname ??
			window.location.pathname;

		await pluginRuntime.runRoute(pathname);
	});
</script>
```

---

# Complete Plugin Example

The following example demonstrates:

* Multiple components
* A route target
* Component props
* Component mounting
* Cleanup

Directory:

```text
src/lib/plugins/plugins/example/
├── index.ts
└── components/
	├── Panel.svelte
	├── Settings.svelte
	└── Button.svelte
```

`Panel.svelte`:

```svelte
<script lang="ts">
	let {
		title = 'Plugin Panel'
	} = $props<{
		title?: string;
	}>();
</script>

<div class="panel">
	<h2>{title}</h2>

	<p>
		This component belongs to the plugin.
	</p>
</div>
```

`Settings.svelte`:

```svelte
<script lang="ts">
	let enabled = $state(true);
</script>

<label>
	<input
		type="checkbox"
		bind:checked={enabled}
	/>

	Plugin enabled
</label>
```

`Button.svelte`:

```svelte
<button
	onclick={() =>
		alert('Hello from the plugin!')
	}
>
	Plugin Button
</button>
```

`index.ts`:

```ts
import type { Plugin } from '$lib/plugins';

import Panel from './components/Panel.svelte';
import Settings from './components/Settings.svelte';
import Button from './components/Button.svelte';

const plugin = {
	id: 'example',

	name: 'Example Plugin',

	version: '1.0.0',

	targets: [
		{
			type: 'route',
			path: '/proxy'
		}
	],

	components: [
		{
			name: 'Panel',
			component: Panel,
			path: './components/Panel.svelte'
		},
		{
			name: 'Settings',
			component: Settings,
			path: './components/Settings.svelte'
		},
		{
			name: 'Button',
			component: Button,
			path: './components/Button.svelte'
		}
	],

	setup({ ui }) {
		const panel = ui.mountComponent(
			'Panel',
			{
				target: 'body',
				props: {
					title: 'Proxy Plugin'
				}
			}
		);

		const settings =
			ui.mountComponent(
				'Settings',
				{
					target: 'body'
				}
			);

		const button =
			ui.mountComponent(
				'Button',
				{
					target: 'body'
				}
			);

		return {
			destroy() {
				panel?.destroy();
				settings?.destroy();
				button?.destroy();
			}
		};
	}
} satisfies Plugin;

export default plugin;
```

When the user enters `/proxy`, all three components are mounted.

When the user leaves `/proxy`, all three are destroyed.

---

# Recommended Plugin Structure

For simple plugins:

```text
my-plugin/
└── index.ts
```

For plugins containing components:

```text
my-plugin/
├── index.ts
└── components/
	├── Panel.svelte
	└── Settings.svelte
```

For larger plugins:

```text
my-plugin/
├── index.ts
├── components/
│	├── Panel.svelte
│	├── Settings.svelte
│	└── Button.svelte
├── utils/
│	└── helpers.ts
├── state.ts
├── events.ts
└── config.ts
```

The `index.ts` file should remain the plugin entry point.

---

# Best Practices

## Use unique plugin IDs

Prefer:

```ts
id: 'proxy-tools'
```

instead of:

```ts
id: 'plugin'
```

---

## Keep components inside `components/`

Unless there is a reason not to, use:

```text
my-plugin/components/
```

for Svelte components.

This keeps plugins predictable and easy to navigate.

---

## Keep route-specific plugins lightweight

If functionality is only needed on one route, use a route target instead of a global layout target.

Prefer:

```ts
targets: [
	{
		type: 'route',
		path: '/settings'
	}
]
```

over:

```ts
targets: [
	{
		type: 'layout'
	}
]
```

when the functionality is only required on `/settings`.

---

## Always clean up

Anything created by `setup()` should be removed by `destroy()` when appropriate.

For components:

```ts
const component =
	ui.mountComponent('Panel');

return {
	destroy() {
		component?.destroy();
	}
};
```

For event listeners:

```ts
window.addEventListener(
	'keydown',
	handler
);

return {
	destroy() {
		window.removeEventListener(
			'keydown',
			handler
		);
	}
};
```

---

# Security

The plugin system executes JavaScript/TypeScript as part of the application.

Plugins should therefore be treated as trusted application code.

Do not allow arbitrary users to upload JavaScript files and execute them directly on the server.

An untrusted third-party plugin system requires a separate sandboxing architecture with restricted APIs and permissions.

The current plugin system is intended for plugins that are included in the application's source and bundled with the application.

---

# Quick Reference

## Plugin

```ts
{
	id: 'my-plugin',
	name: 'My Plugin',
	version: '1.0.0',

	targets: [
		{ type: 'startup' },
		{ type: 'layout' },
		{ type: 'route', path: '/settings' },
		{ type: 'route', path: '/games/*' }
	],

	components: [
		{
			name: 'Panel',
			component: Panel
		}
	],

	setup({ ui, route, browser, getPlugin }) {
		const panel =
			ui.mountComponent('Panel');

		return {
			destroy() {
				panel?.destroy();
			}
		};
	}
}
```

## Targets

```ts
{ type: 'startup' }
```

Runs once at startup.

```ts
{ type: 'layout' }
```

Runs globally.

```ts
{
	type: 'route',
	path: '/settings'
}
```

Runs on a specific route.

```ts
{
	type: 'route',
	path: '/games/*'
}
```

Runs on a route and its subroutes.

## Components

```ts
components: [
	{
		name: 'Panel',
		component: Panel
	},
	{
		name: 'Settings',
		component: Settings
	}
]
```

## Mount

```ts
ui.mountComponent('Panel');
```

## Mount with a target

```ts
ui.mountComponent('Panel', {
	target: '#container'
});
```

## Mount with props

```ts
ui.mountComponent('Panel', {
	target: '#container',

	props: {
		title: 'Hello'
	}
});
```

## Direct mount

```ts
ui.mount(MyComponent, {
	target: '#container'
});
```

## Cleanup

```ts
return {
	destroy() {
		panel?.destroy();
	}
};
```

---

# Summary

The plugin system provides a centralized way to extend the application without modifying individual routes.

The basic structure is:

```text
src/lib/plugins/
├── core/
│   ├── types.ts
│   ├── registry.ts
│   ├── loader.ts
│   ├── runtime.ts
│   └── ui.ts
│
└── plugins/
	├── plugin-a/
	│   ├── index.ts
	│   └── components/
	│       ├── Panel.svelte
	│       └── Settings.svelte
	│
	└── plugin-b/
		└── index.ts
```

Plugins are automatically discovered, registered, and executed.

They can run globally or on specific routes and can contain as many Svelte components as needed.

The recommended component convention is:

```text
plugin/components/*.svelte
```

while still allowing plugins to specify components located elsewhere.

The plugin runtime is responsible for initialization and lifecycle management, while the plugin UI API handles Svelte component mounting and unmounting.
