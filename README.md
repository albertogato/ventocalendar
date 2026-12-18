# VentoCalendar

A lightweight and intuitive events calendar plugin for WordPress.

Official development repository for [VentoCalendar on WordPress.org](https://wordpress.org/plugins/ventocalendar/).

Current stable version: **1.4.0** · Tested up to **WordPress 7.2**

## What's New in 1.4.0

VentoCalendar now supports the WordPress Abilities API. On WordPress 6.9 or later, integrations can list published events, look up their public details, and create or update event drafts. With the optional WordPress MCP Adapter, a compatible assistant can use those same abilities—for example, to check next week's schedule and prepare a workshop draft for review.

## About

VentoCalendar is a powerful yet simple WordPress plugin for creating and managing events. It provides an intuitive interface for adding events with start and end dates, customizable colors, and an interactive calendar view.

Key characteristics:

- Custom Event Post Type
- Gutenberg blocks and shortcodes
- REST API endpoints for integrations
- WordPress Abilities API with optional MCP integration
- Optional event locations and interactive maps
- No ads, no tracking, and no mandatory external services for the core calendar
- Fully self-hosted and GPL licensed

The plugin follows WordPress coding standards and best practices and is designed to work with any properly coded theme.

## Features

- Custom Event Post Type with start and end dates
- Color-coded events
- Monthly calendar view and event list view
- Event locations and addresses
- Optional interactive maps for events
- Map location picker
- No Google Maps API key or Google account required
- Gutenberg blocks for calendar and event info
- Flexible shortcodes
- Built-in REST API
- Fully responsive
- Internationalization ready

## REST API

Base endpoint:

`GET /wp-json/ventocalendar/v1/events`

Optional parameters:

- `start` — Start date filter (Y-m-d)
- `end` — End date filter (Y-m-d)

The public endpoint returns an array of published events with dates, times, color, and permalink. Supply both `start` and `end` to filter by an inclusive date range. It includes events that overlap the range even if they started earlier.

## Abilities API and MCP

| Ability | What it does |
| --- | --- |
| `ventocalendar/list-events` | Lists published events that overlap a date range. |
| `ventocalendar/get-event` | Retrieves the public details of an event by ID. |
| `ventocalendar/create-event-draft` | Creates a draft and returns its WordPress edit link. |
| `ventocalendar/update-event-draft` | Updates an existing draft without publishing it. |

Creating or updating a draft requires an authenticated WordPress user with the appropriate permissions. Publication stays in the WordPress editor.

To use these abilities from a compatible assistant, install and activate the optional [WordPress MCP Adapter](https://wordpress.org/plugins/mcp-adapter/), then connect your client using the [adapter setup guide](https://github.com/WordPress/mcp-adapter/blob/trunk/docs/getting-started/site-owners.md). Use **Discover Abilities** to find VentoCalendar's operations and **Execute Ability** to call one. The abilities are not exposed directly through the WordPress Abilities REST API; the calendar endpoint above remains available independently.

## Development

This repository contains the source code of the VentoCalendar WordPress plugin.

The codebase follows WordPress coding standards and best practices.

The plugin's own PHP, JavaScript, and CSS are available for direct inspection and modification.

Releases published here correspond to the versions available on WordPress.org.

## File Structure

- `admin/` - Admin area functionality
- `public/` - Frontend functionality
- `includes/` - Core plugin classes
- `includes/abilities/` - Registration and callbacks for the WordPress Abilities API
- `includes/blocks/` - Gutenberg block classes
- `includes/cpt/` - Custom post type definitions
- `includes/events/` - Shared event queries, field validation, and draft persistence
- `languages/` - Translation files

## Contributing

Contributions are welcome.

- Open an issue for bug reports or feature requests
- Submit pull requests for improvements or fixes

Please follow WordPress coding standards.

## License

This plugin is free software released under the GNU General Public License, version 2 or later.

## Author

Developed and maintained by **Alberto Gato Otero**.

WordPress.org profile: https://profiles.wordpress.org/albertogato/

Donations: https://ko-fi.com/albertogato
