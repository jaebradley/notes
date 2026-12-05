# [The AHA Stack](https://flaviocopes.com/the-aha-stack/)
* `Astro` does any server-side rendering
* `htmx` handles any client-server interactivity after page load
  * For example, when a user clicks a button that changes some state stored on a database server, `htmx` executes the HTTP request, receives an HTML fragment, and swaps that fragment onto the page
* `Alpine.js` handles browser-only interactivity
  * When a user opens a dropdown or toggles a confirmation prompt, `Alpine.js` updates that local UI state in the HTML

## Astro
* Astro templates are server-side rendered at build time or at request time
* Astro's island architecture lets one inject a React component on a specific page that requires a large degree of interactivity without turning the entire application into a single-page application
* Author appreciates Astro's flexibility
  * Mixing static pages with on-demand server routes
  * Reading `FormData` and cookies via standard Web APIs
  * Deploying to Cloudflare Workers
  * Getting started requires very few dependencies
* Author notes that Astro can be swapped for Rails/Django/Rust/any backend language where a server returns data as HTML pages and partials
  * Author picks Astro so the whole stack is JavaScript/TypeScript
 
## `htmx`
* Lets any HTML element send an HTTP request (not just `<a>` and `<form>` elements)
* Any DOM event can trigger an HTTP request, not just clicks and form submissions
* Can use the HTTP verbs `PUT`, `DELETE`, and `PATCH` alongside `GET` and `POST`
* Can replace a target element on the page with an HTML fragment instead of reloading the entire screen
* Loads from a single `<script>` tag

## `Alpine.js`
* Author distinguishes between `htmx` and `Alpine.js` as
  * `htmx` owns everything that crosses back-and-forth across the network boundary with the server
  * `Alpine.js` owns temporary UI state that only exists client-side

## `htmx` 4 changes
* Responses with `4xx` or `5xx` status codes are swapped like any other response (helps with `422` validation errors)
* Back-button navigation requests the page from the server again instead of restoring stale DOM snapshots from `localStorage`

## HTML-First and Simplicity
* One core rule: the server owns state and returns HTML partials or documents
* When a user needs to change server-side state, an (Astro) endpoint returns an HTML partial and `htmx` injects/replaces it into the page
