# Plugin System

Retini includes a built-in plugin system that allows functionality to be added without modifying the application's existing routes or components.

Plugins are automatically discovered from `src/lib/plugins/plugins/`, registered with the plugin registry, and executed by the plugin runtime according to their configured targets.

## Overview

The plugin system has three main execution targets:

* **Startup** — Runs once when the plugin system starts.
* **Layout** — Runs globally when the application starts.
* **Route** — Runs when a matching route is entered.

A plugin can use multiple targets at the same time.

For example:

```ts
targets: [
	{ type: 'startup' },
	{ type: 'layout' },
	{ type: 'route', path: '/settings' }
]
```

This plugin will execute during startup, globally through the layout, and when the `/settings` route is active.

---

# Plugin Directory

Plugins are stored in:

```text
src/
└── lib/
    └── plugins/
        ├── core/
        │   ├── types.ts
        │   ├── registry.ts
        │   ├── loader.ts
        │   └── runtime.ts
        │
        ├── plugins/
        │   ├── example/
        │   │   └── index.ts
        │   └── my-plugin/
        │       └── index.ts
        │
        └── index.ts
```

The important directory for creating plugins is:

```text
src/lib/plugins/plugins/
```

Each plugin should have its own directory:

```text
src/lib/plugins/plugins/my-plugin/index.ts
```

The plugin loader automatically discovers plugin `index.ts` files, so plugins do not need to be manually imported into the application.

---

# Creating a Plugin

Create a new directory:

```text
src/lib/plugins/plugins/my-plugin/
```

Then create:

```text
src/lib/plugins/plugins/my-plugin/index.ts
```

A basic plugin looks like this:

```ts
import type { Plugin } from '$lib/plugins';

const myPlugin = {
	id: 'my-plugin',
	name: 'My Plugin',
	version: '1.0.0',

	targets: [
		{
			type: 'startup'
		}
	],

	setup(context) {
		console.log('My Plugin is running!');

		return {
			destroy() {
				console.log('My Plugin was destroyed.');
			}
		};
	}
} satisfies Plugin;

export default myPlugin;
```

After creating the file, the plugin loader will automatically find it.

No additional import is required.

---

# Plugin Properties

Every plugin has four required properties.

## `id`

A unique identifier for the plugin.

```ts
id: 'my-plugin'
```

The ID should be unique across the application.

Use lowercase names with hyphens where possible:

```ts
id: 'dark-mode'
id: 'proxy-tools'
id: 'game-enhancer'
```

Do not use the same ID for multiple plugins.

---

## `name`

The human-readable plugin name.

```ts
name: 'My Plugin'
```

This can be displayed in a plugin manager or settings interface.

---

## `version`

The plugin version.

```ts
version: '1.0.0'
```

Semantic versioning is recommended:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
1.0.0
1.1.0
2.0.0
```

---

## `targets`

`targets` determines where and when the plugin executes.

```ts
targets: [
	{ type: 'startup' }
]
```

A plugin can have multiple targets:

```ts
targets: [
	{ type: 'startup' },
	{ type: 'layout' },
	{ type: 'route', path: '/settings' }
]
```

---

# Startup Plugins

Startup plugins use:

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

They are useful for initialization tasks such as:

* Registering global functionality
* Initializing plugin state
* Loading configuration
* Setting up services
* Preparing event handlers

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
		console.log('Application initialized by plugin.');
	}
};

export default plugin;
```

---

# Layout Plugins

Layout plugins use:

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

Layout plugins are global plugins and are initialized when the application starts.

They are useful for functionality that should exist throughout the application, such as:

* Global keyboard shortcuts
* Global event listeners
* Global UI
* Application-wide functionality
* Global integrations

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
				console.log('F2 pressed');
			}
		};

		window.addEventListener('keydown', handleKeyDown);

		return {
			destroy() {
				window.removeEventListener('keydown', handleKeyDown);
			}
		};
	}
};

export default plugin;
```

---

# Route Plugins

Route plugins execute only when the user visits a matching route.

Use:

```ts
{
	type: 'route',
	path: '/settings'
}
```

For example:

```ts
targets: [
	{
		type: 'route',
		path: '/settings'
	}
]
```

The plugin will execute when the current route is:

```text
/settings
```

It will not execute on unrelated routes.

---

# Wildcard Routes

Route targets support `/*` wildcards.

For example:

```ts
targets: [
	{
		type: 'route',
		path: '/games/*'
	}
]
```

This matches:

```text
/games
/games/slope
/games/minecraft
/games/foo
/games/foo/bar
```

But does not match:

```text
/settings
/proxy
/about
```

This is useful for plugins that apply to an entire section of the application.

---

# Multiple Routes

A plugin can target multiple routes.

```ts
targets: [
	{
		type: 'route',
		path: '/proxy'
	},
	{
		type: 'route',
		path: '/settings'
	}
]
```

The same plugin will execute on both routes.

---

# Combining Targets

Targets can be freely combined.

For example:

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

This allows a plugin to have both global and route-specific behavior.

---

# Plugin Context

The `setup()` function receives a plugin context.

```ts
setup(context) {
	console.log(context);
}
```

The current context contains:

```ts
interface PluginContext {
	route: string;
	browser: boolean;
	getPlugin<T = Plugin>(id: string): T | undefined;
}
```

## `context.route`

Contains the route where the plugin is executing.

For example:

```ts
setup(context) {
	console.log(context.route);
}
```

For a route plugin:

```text
/proxy
```

For a startup plugin, the route is empty.

---

## `context.browser`

Indicates whether the plugin is executing in the browser.

```ts
setup(context) {
	if (context.browser) {
		console.log('Running in the browser.');
	}
}
```

This can be used before accessing browser-only APIs such as:

```ts
window
document
localStorage
```

---

## `context.getPlugin()`

Plugins can access other registered plugins.

```ts
setup(context) {
	const otherPlugin = context.getPlugin('other-plugin');

	console.log(otherPlugin);
}
```

This can be useful when plugins need to integrate with each other.

---

# Plugin Cleanup

Plugins can optionally return a `destroy()` function.

```ts
setup() {
	const handleClick = () => {
		console.log('Clicked!');
	};

	document.addEventListener('click', handleClick);

	return {
		destroy() {
			document.removeEventListener('click', handleClick);
		}
	};
}
```

The runtime calls `destroy()` when the plugin is no longer active.

This is particularly important for route plugins.

For example, if a plugin targets:

```ts
{
	type: 'route',
	path: '/proxy'
}
```

and the user leaves `/proxy`, its `destroy()` function is called.

Always clean up:

* Event listeners
* Timers
* Intervals
* Observers
* DOM elements
* Subscriptions
* Other resources created by the plugin

---

# Complete Example

The following is a complete route plugin:

```ts
import type { Plugin } from '$lib/plugins';

const proxyTools = {
	id: 'proxy-tools',
	name: 'Proxy Tools',
	version: '1.0.0',

	targets: [
		{
			type: 'route',
			path: '/proxy'
		}
	],

	setup(context) {
		console.log(`Proxy Tools loaded on ${context.route}`);

		const button = document.createElement('button');

		button.textContent = 'Plugin Button';

		button.addEventListener('click', () => {
			alert('Hello from the plugin!');
		});

		document.body.appendChild(button);

		return {
			destroy() {
				button.remove();
			}
		};
	}
} satisfies Plugin;

export default proxyTools;
```

Directory:

```text
src/
└── lib/
    └── plugins/
        └── plugins/
            └── proxy-tools/
                └── index.ts
```

Visiting:

```text
/proxy
```

will execute the plugin.

Leaving `/proxy` will call:

```ts
destroy()
```

---

# Plugin Lifecycle

The plugin lifecycle is handled by the plugin runtime.

The general flow is:

```text
Application starts
        │
        ▼
Plugin Loader
        │
        ▼
Discover plugins
        │
        ▼
Plugin Registry
        │
        ▼
Startup plugins
        │
        ▼
Layout plugins
        │
        ▼
User navigates
        │
        ▼
Route matching
        │
        ▼
Matching route plugins
        │
        ▼
Plugin setup()
        │
        ▼
User leaves route
        │
        ▼
Plugin destroy()
```

---

# Plugin Loader

The loader uses Vite's `import.meta.glob()` to automatically discover plugins.

Conceptually:

```ts
const pluginModules = import.meta.glob('../plugins/*/index.ts', {
	eager: true
});
```

This means adding:

```text
src/lib/plugins/plugins/my-plugin/index.ts
```

automatically makes the plugin available.

You do not need:

```ts
import myPlugin from './plugins/my-plugin';
```

in the application's layout or runtime.

---

# Plugin Registry

The registry stores all discovered plugins.

It provides methods such as:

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

And route-specific lookup:

```ts
pluginRegistry.getRoutePlugins('/proxy');
```

The registry is responsible for determining which plugins apply to a particular route.

---

# Plugin Runtime

The runtime is responsible for executing plugins.

Start the runtime with:

```ts
await pluginRuntime.start();
```

Run route plugins with:

```ts
await pluginRuntime.runRoute('/proxy');
```

Destroy route plugins with:

```ts
await pluginRuntime.destroyRoutePlugins();
```

Destroy the entire plugin system with:

```ts
await pluginRuntime.destroy();
```

The application's root layout initializes the runtime:

```ts
onMount(async () => {
	await pluginRuntime.start();
});

afterNavigate(async ({ to }) => {
	const pathname = to?.url.pathname ?? window.location.pathname;

	await pluginRuntime.runRoute(pathname);
});
```

---

# Recommended Plugin Structure

For larger plugins, use multiple files instead of putting everything into `index.ts`.

For example:

```text
src/lib/plugins/plugins/my-plugin/
├── index.ts
├── config.ts
├── state.ts
├── events.ts
├── components/
│   └── PluginPanel.svelte
└── utils/
    └── helpers.ts
```

`index.ts` should act as the plugin entry point:

```ts
import type { Plugin } from '$lib/plugins';
import { initialize } from './events';

const plugin = {
	id: 'my-plugin',
	name: 'My Plugin',
	version: '1.0.0',

	targets: [
		{
			type: 'layout'
		}
	],

	setup() {
		return initialize();
	}
} satisfies Plugin;

export default plugin;
```

This keeps the plugin itself organized while maintaining a single entry point for the loader.

---

# Best Practices

## Use unique IDs

Bad:

```ts
id: 'plugin'
```

Better:

```ts
id: 'proxy-tools'
```

The ID is used internally to identify the plugin.

---

## Always clean up resources

If your plugin creates an event listener:

```ts
window.addEventListener('keydown', handler);
```

remove it:

```ts
destroy() {
	window.removeEventListener('keydown', handler);
}
```

This prevents memory leaks and duplicated event handlers.

---

## Keep route plugins lightweight

Route plugins are initialized when their route becomes active.

Avoid expensive initialization unless it is necessary.

---

## Use the smallest target possible

If functionality is only needed on `/settings`, use:

```ts
targets: [
	{
		type: 'route',
		path: '/settings'
	}
]
```

instead of:

```ts
targets: [
	{
		type: 'layout'
	}
]
```

Global plugins remain active throughout the application, so route-specific functionality should generally use route targets.

---

# Security

The current plugin architecture is intended for plugins that are part of the application's source code.

Plugins are TypeScript/JavaScript code and therefore have access to browser APIs available to the application.

Do **not** implement a feature that allows arbitrary users to upload JavaScript and execute it directly in the application's server environment.

For an untrusted third-party plugin ecosystem, plugins should instead run inside a sandboxed environment with a restricted API.

---

# Adding a New Plugin

To add a plugin:

1. Create a directory under `src/lib/plugins/plugins/`.
2. Create an `index.ts` file.
3. Export a plugin as the default export.
4. Give the plugin a unique ID.
5. Define its targets.
6. Implement `setup()`.
7. Optionally return `destroy()` for cleanup.
8. Start the application.

Example:

```text
src/lib/plugins/plugins/
└── my-plugin/
    └── index.ts
```

```ts
import type { Plugin } from '$lib/plugins';

const plugin = {
	id: 'my-plugin',
	name: 'My Plugin',
	version: '1.0.0',

	targets: [
		{
			type: 'route',
			path: '/my-route'
		}
	],

	setup() {
		console.log('My plugin is active!');
	}
} satisfies Plugin;

export default plugin;
```

No additional registration or import is required.

The plugin loader will discover and register it automatically.
