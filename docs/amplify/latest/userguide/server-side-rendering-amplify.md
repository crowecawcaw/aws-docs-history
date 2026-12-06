

# Frameworks

**Welcome to the new AWS Amplify**  
Amplify now puts hosting, a Postgres database, and sign-in in one AWS account. Deploy from your terminal or from Git, check every change in a preview first, and roll back in one step if something breaks.  
Looking for Amplify Hosting? See the [Amplify Hosting User Guide](https://docs.aws.amazon.com/amplify/hosting/userguide/welcome.html).

Amplify supports multiple web frameworks. For example, you can host a single-page app that you build with React and Vite, Vue, or Angular. You can also host a server-rendered app that you build with Next.js, Nuxt, Astro, or SvelteKit. Amplify detects your framework, so you get the correct build settings when you create an app. This applies in the Amplify console. It also applies in the Amplify CLI when you run `aws amplifygen3 create` or `aws amplifygen3 local init`. If you have an `amplify.jsonc` file, your configuration file settings always take priority. For more information about the `amplify.jsonc` configuration file, see [Configuration reference](yml-specification-syntax.md).

To create and deploy your first app, see [Get started with Amplify](getting-started.md).

The following frameworks have Amplify adapters. An adapter is required only to run a framework’s server-side rendering (SSR) code. A framework’s static output deploys without an adapter.
+  [Astro](astro-support.md) 
+  [Next.js](ssr-amplify-support.md) 
+  [Nuxt](nuxt-support.md) 
+  [SvelteKit](sveltekit-support.md) 

The following frameworks are automatically detected in your source code. When you create an app that uses one of these frameworks, Amplify fills in the install, build, and output build settings for you.
+ Next.js
+ Nuxt
+ React Router
+ Remix
+ SvelteKit
+ Redwood
+ Astro
+ Gatsby
+ SolidStart
+ Vite
+ VuePress
+ VitePress
+ Docusaurus
+ Eleventy
+ Angular
+ Vue
+ Webpack
+ Meteor
+ Hydrogen (Shopify)
+ TanStack Start
+ Analog
+ Create React App
+ Svelte

**Topics**
+ [Next.js](ssr-amplify-support.md)
+ [Nuxt](nuxt-support.md)
+ [Astro](astro-support.md)
+ [SvelteKit](sveltekit-support.md)
+ [SSR supported features](ssr-supported-features.md)