# Heat Map Graph Plugin

## Overview

**Heat Map Graph** is a WordPress plugin that allows administrators to create and display interactive heat maps using custom SQL queries on WordPress database tables. The plugin provides a simple UI to configure SQL queries, map fields, and select color ranges, making it easy to visualize data trends using heat maps.

- **Plugin URI:** [Heat Map Graph Plugin](https://hayan.mamouns.xyz/heat-map-graph-plugin/)
- **Author:** [Hayan Mamoun](https://hayan.mamouns.xyz/)
- **Contributors:** exedotcom.ca
- **Tags:** heatmap, charts, analytics, sql, shortcode
- **Requires WP Version:** 6.0 or later
- **Tested up to:** 6.6
- **Stable Tag:** 1.0.0
- **License:** GPLv2 or later ([License URI](https://www.gnu.org/licenses/gpl-2.0.html))

## Features

- **Custom SQL Queries:** Build heat maps from a single SQL SELECT statement targeting WordPress tables.
- **Field Mapping:** Configure which columns from the query represent rows, columns, and values.
- **Color Range:** Select hex colors for minimum and maximum values in the heat map.
- **Shortcode Integration:** Easily embed heat maps on posts or pages using `[heat_map_graph id="123"]`.
- **Security:** 
  - Only SELECT queries are allowed, targeting core WordPress tables.
  - DML/DDL keywords (INSERT, UPDATE, DELETE, DROP, etc.) are blocked.
  - No multiple statements.
  - Admin-only interface with nonces and strict sanitization.
- **Sample Heat Maps:** Upon activation, two sample heat maps are created:
  - Posts per Day per Category (Last 30 Days)
  - Number of Post Tags per Category

## How It Works

1. **Configure a Heat Map:**  
   - Enter an SQL SELECT query (WordPress core tables only).
   - Map the query result fields for rows, columns, and values.
   - Choose color range for display.
   - Set status (enable/disable).

2. **Display Using Shortcode:**  
   Place the shortcode `[heat_map_graph id="<ID>"]` in any post or page to render the configured heat map.

## Installation

1. Upload the plugin folder `heat-map-graph` to `/wp-content/plugins/`.
2. Activate the plugin from the WordPress admin dashboard.
3. Use the "Heat Map Graph" option in the admin menu to create a new heat map or use the provided samples.
4. Insert the shortcode `[heat_map_graph id="<ID>"]` where you want the heat map to appear.

## Frequently Asked Questions

**Q: Which tables can I query?**  
A: Only WordPress core tables, using your site’s `$wpdb->prefix`.

**Q: Can I pass parameters?**  
A: No dynamic user input is supported for security. Use static queries or views.

## Changelog

### 1.0.0
- Initial release

## Upgrade Notice

### 1.0.0
- Initial release

## Additional Resources

- [Official Plugin Page](https://hayan.mamouns.xyz/heat-map-graph-plugin/)
- [Author's Website](https://hayan.mamouns.xyz/)
