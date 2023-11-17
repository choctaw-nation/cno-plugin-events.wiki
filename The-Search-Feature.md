This plugin comes with a simple React-powered search feature to look up events. It has 1 requirement: WPGraphQL must be installed (also, Smart Cache for WPGraphQL is a recommended addition).

## Non-JS powered Options & Fallbacks

At the top of `archive-choctaw-events.php` is the following
```php
<?php if ( class_exists( 'WPGraphQL' ) ) : ?>
<?php wp_enqueue_script( 'choctaw-events-search' ); ?>
<div class="row">
  <div class="col">
    <h1 class="my-5">Events</h1>
  </div>
</div>
<div id="app">This page requires Javascript to run.</div>
<?php
else :
// ... rest of file ... 

```

What's Happening:
1. Checks if WPGraphQL is installed
2. Enqueues the Javascript App
3. Adds a message if Javascript is not enabled.

Since the plugin comes with a template override, it should be pretty straightforward to create a `templates/archive-choctaw-events.php` file and folder in your theme to _not_ use React (in favor of nothing or Search & Filter Pro).

## React-Powered Search

This app is powered by React, [Fuse.js](https://www.fusejs.io/) for fuzzy searching, [date-fns](https://date-fns.org/) for date manipulation helper functions, and [Material UI](https://mui.com/material-ui/) for unified form elements across browsers.

Quick Notes:
- All logic lives inside of the `src/js/search` directory. 
- The app is powered by 3 custom hooks: `useFilters`, `useGetPosts`, and `useSearch`
- `utilities/graphql-helpers` is probably where you want to make edits when first building the app to suite your needs.

### How it Works

Essentially, the app makes a request to WordPress (via graphql) that gets _all_ relevant post data (posts, taxonomies), and delivers it to the client. Since this initial request is cached, it shouldn't affect performance for the end user (except for the first user who loads the page after a cache-purge).

From there, the first load is stored in the client device's memory and fuzzy-searching/filtering is handled entirely client-side. It makes the app super responsive and doesn't require any new data fetching until the user clicks on an event.

The initial query is set and transformed in `utilities/graphql-helpers/initalQuery.ts`. It's easiest to edit the query with the built-in graphiQL IDE in the WordPress dashboard and simply copy-paste it into the file. From there, you may need to update the `destructureData.ts` and `types.ts` file, although the `types.ts` file is simply to get rid of all the red squigglies in your code editor.