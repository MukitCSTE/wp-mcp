# MCP Adapter Deployment Guide for JTL Software

This guide explains how to set up the MCP (Model Context Protocol) Adapter on your live WordPress website at **https://www.jtl-software.com** to enable AI clients like Claude to access your WordPress content.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Plugin Installation](#plugin-installation)
3. [WordPress Configuration](#wordpress-configuration)
4. [AI Client Configuration](#ai-client-configuration)
5. [Testing the Connection](#testing-the-connection)
6. [Security Best Practices](#security-best-practices)
7. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, ensure your WordPress installation meets these requirements:

| Requirement | Version |
|-------------|---------|
| WordPress | 6.8 or higher |
| PHP | 7.4 or higher |
| HTTPS | Required for production |
| REST API | Enabled (default in WordPress) |

### WordPress Version Compatibility

| WordPress Version | Abilities API |
|-------------------|---------------|
| **6.9+** | Built-in (no extra plugin needed) |
| **6.8.x** | Requires separate [Abilities API plugin](https://github.com/WordPress/abilities-api/releases/tag/v0.4.0) |

---

## Plugin Installation

### Step 1: Install Abilities API Plugin (WordPress 6.8.x only)

> **Note:** Skip this step if you are running WordPress 6.9 or higher - the Abilities API is built into core.

For WordPress 6.8.x, you must install the Abilities API plugin first:

1. Download [abilities-api v0.4.0](https://github.com/WordPress/abilities-api/archive/refs/tags/v0.4.0.zip)
2. In WordPress Admin, go to **Plugins > Add New > Upload Plugin**
3. Upload the zip file and click **Install Now**
4. Click **Activate**

### Step 2: Install MCP Adapter Plugin

**Option A: Via GitHub Release**

1. Download the MCP Adapter plugin from [GitHub Releases](https://github.com/WordPress/mcp-adapter/releases/latest)
2. In WordPress Admin, go to **Plugins > Add New > Upload Plugin**
3. Upload the zip file and click **Install Now**
4. Click **Activate**

**Option B: Via Composer (Recommended for developers)**

```bash
cd /path/to/wordpress
composer require wordpress/abilities-api wordpress/mcp-adapter
```

### Step 3: Install MCP Adapter Readonly Abilities Plugin

1. Download the plugin: [mcp-adapter-readonly-abilities-1.0.0.zip](https://github.com/MukitCSTE/wp-readonly-mcp-abilities/releases/download/v1.0.0/mcp-adapter-readonly-abilities-1.0.0.zip)
2. In WordPress Admin, go to **Plugins > Add New > Upload Plugin**
3. Upload the zip file and click **Install Now**
4. Click **Activate**

### Step 4: Verify Plugin Activation Order

**IMPORTANT:** Activate plugins in this specific order:

1. **First:** Abilities API (WordPress 6.8.x only)
2. **Second:** MCP Adapter
3. **Third:** MCP Adapter Readonly Abilities

To verify all plugins are active:
- Go to **Plugins** in WordPress Admin
- Confirm all required plugins show as **Active**

---

## WordPress Configuration

### Step 1: Create a Dedicated WordPress User

Create a user specifically for MCP access with minimal permissions:

1. Go to **Users > Add New**
2. Fill in the details:
   - **Username:** `mcp-reader` (or similar)
   - **Email:** Use a valid email address
   - **Role:** **Subscriber** (read-only access)
3. Click **Add New User**

### Step 2: Generate Application Password

Application Passwords allow secure API access without exposing the main user password.

1. Log in as the MCP user (or as admin, then edit the MCP user)
2. Go to **Users > Profile** (or **Users > All Users** and click **Edit** on the MCP user)
3. Scroll down to **Application Passwords** section
4. Enter a name: `Claude MCP` (or any descriptive name)
5. Click **Add New Application Password**
6. **IMPORTANT:** Copy the generated password immediately
   - It will look like: `xxxx xxxx xxxx xxxx xxxx xxxx`
   - Spaces are fine - they will be ignored by the client
   - This password is shown only once!

### Step 3: Verify REST API Endpoint

After plugin activation, verify the MCP endpoint is accessible:

```
https://www.jtl-software.com/wp-json/mcp/mcp-adapter-default-server
```

You should see a JSON response (may require authentication).

---

## AI Client Configuration

### Claude Desktop Configuration

Add this configuration to your Claude Desktop settings file:

**macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
**Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "jtl-software": {
      "command": "npx",
      "args": [
        "-y",
        "@automattic/mcp-wordpress-remote@latest"
      ],
      "env": {
        "WP_API_URL": "https://www.jtl-software.com/wp-json/mcp/mcp-adapter-default-server",
        "WP_API_USERNAME": "mcp-reader",
        "WP_API_PASSWORD": "xxxx xxxx xxxx xxxx xxxx xxxx"
      }
    }
  },
  "preferences": {
    "coworkWebSearchEnabled": true,
    "sidebarMode": "chat",
    "coworkScheduledTasksEnabled": true
  }
}
```

**Replace:**
- `WP_API_USERNAME`: The WordPress username you created
- `WP_API_PASSWORD`: The Application Password you generated (spaces are OK)

### Claude Code Configuration

Add the MCP server to your Claude Code settings:

```json
{
  "mcpServers": {
    "jtl-software": {
      "command": "npx",
      "args": [
        "-y",
        "@automattic/mcp-wordpress-remote@latest"
      ],
      "env": {
        "WP_API_URL": "https://www.jtl-software.com/wp-json/mcp/mcp-adapter-default-server",
        "WP_API_USERNAME": "mcp-reader",
        "WP_API_PASSWORD": "xxxx xxxx xxxx xxxx xxxx xxxx"
      }
    }
  }
}
```

### VS Code / Cursor Configuration

For VS Code with Claude extension or Cursor, add to your MCP settings:

```json
{
  "mcpServers": {
    "jtl-software": {
      "command": "npx",
      "args": [
        "-y",
        "@automattic/mcp-wordpress-remote@latest"
      ],
      "env": {
        "WP_API_URL": "https://www.jtl-software.com/wp-json/mcp/mcp-adapter-default-server",
        "WP_API_USERNAME": "mcp-reader",
        "WP_API_PASSWORD": "xxxx xxxx xxxx xxxx xxxx xxxx"
      }
    }
  }
}
```

---

## Testing the Connection

### Test from Claude

Once configured, restart your AI client and try these prompts:

**Basic Connection Test:**
```
List all available MCP tools from the jtl-software server
```

**Content Tests:**
```
Get my latest 5 blog posts from JTL Software website
```

```
List all pages on the site
```

```
Show all categories used on the site
```

### Available Abilities (Tools)

After setup, these read-only abilities will be available:

| Ability | Description |
|---------|-------------|
| `reader/get-posts` | Get all published posts with pagination and search |
| `reader/get-post` | Get a single post by ID |
| `reader/get-pages` | Get all published pages |
| `reader/get-categories` | Get all categories |
| `reader/get-tags` | Get all tags |
| `reader/get-comments` | Get approved comments (filter by post) |
| `reader/get-media` | Get media attachments (filter by mime type) |
| `reader/get-media-item` | Get a single media item by ID |

### Example Claude Prompts

**Posts:**
- "Get my latest 10 blog posts"
- "Search for posts about 'tutorial'"
- "Show me the full content of post ID 42"

**Pages:**
- "List all pages on my site"

**Comments:**
- "Get recent comments"
- "Show comments on post ID 15"

**Media:**
- "List all images in my media library"
- "Get details for media ID 100"
- "Show all PDF files"

---

## Security Best Practices

### 1. Use Subscriber Role Only

The MCP user should have **Subscriber** role - the most restricted WordPress role. This ensures:
- No write access to content
- No admin capabilities
- Only read permissions

### 2. Application Password Security

- Generate unique Application Passwords for each client/integration
- Revoke passwords that are no longer in use
- Never share Application Passwords via insecure channels

### 3. HTTPS Required

Always use HTTPS for production:
- Protects credentials in transit
- Prevents man-in-the-middle attacks
- Required for secure API communication

### 4. Monitor Access Logs

Regularly review:
- WordPress login attempts
- REST API access logs
- Unusual activity patterns

### 5. Keep Plugins Updated

- Update MCP Adapter when new versions are released
- Update WordPress core regularly
- Monitor for security advisories

---

## Troubleshooting

### Connection Failed

**Issue:** AI client cannot connect to WordPress

**Solutions:**
1. Verify the URL is correct: `https://www.jtl-software.com/wp-json/mcp/mcp-adapter-default-server`
2. Test the URL in a browser (should return JSON)
3. Check if REST API is enabled in WordPress
4. Verify HTTPS certificate is valid

### Authentication Error

**Issue:** 401 Unauthorized or 403 Forbidden

**Solutions:**
1. Verify username is correct
2. Regenerate Application Password
3. Check user has Subscriber role or higher
4. Ensure Application Passwords feature is enabled

### Application Passwords Not Visible

**Issue:** "Application Passwords" section is missing in User Profile

Application Passwords require HTTPS in production or a development environment type.

**Solution 1: Set Environment Type (Recommended)**

Add to `wp-config.php`:

```php
define( 'WP_ENVIRONMENT_TYPE', 'local' );
```

Valid values: `local`, `development`, `staging`, `production`

- **local/development**: Application Passwords work without HTTPS
- **production**: HTTPS is required

**Solution 2: Force Enable Application Passwords**

Add to `wp-config.php` (before `require_once ABSPATH . 'wp-settings.php';`):

```php
add_filter( 'wp_is_application_passwords_available', '__return_true' );
```

**Solution 3: Enable for Specific Users**

Add to theme's `functions.php`:

```php
add_filter( 'wp_is_application_passwords_available_for_user', '__return_true' );
```

### Plugin Conflict

**Issue:** MCP endpoint returns error

**Solutions:**
1. Deactivate other plugins temporarily to isolate conflict
2. Check error logs: `wp-content/debug.log`
3. Ensure correct plugin activation order:
   - WordPress 6.8.x: Abilities API → MCP Adapter → Readonly Abilities
   - WordPress 6.9+: MCP Adapter → Readonly Abilities

### No Tools Available

**Issue:** AI client connects but shows no tools

**Solutions:**
1. Verify MCP Adapter Readonly Abilities plugin is active
2. Check plugin activation order (Abilities API → MCP Adapter → Readonly Abilities)
3. Clear any caching plugins
4. Try reconnecting the AI client

### Abilities API Not Found

**Issue:** MCP Adapter shows error "Abilities API not available"

**Solutions:**
1. **WordPress 6.8.x:** Install the [Abilities API plugin](https://github.com/WordPress/abilities-api/archive/refs/tags/v0.4.0.zip)
2. **WordPress 6.9+:** The Abilities API is built-in; ensure WordPress is updated
3. Activate Abilities API plugin **before** MCP Adapter
4. Deactivate and reactivate MCP Adapter after installing Abilities API

### REST API Disabled

**Issue:** `/wp-json/` returns 404

**Solutions:**
1. Go to **Settings > Permalinks** and click **Save Changes** (rebuilds rewrite rules)
2. Check if security plugin is blocking REST API
3. Verify `.htaccess` file has correct rewrite rules

### Debug Mode

To enable debugging, add to `wp-config.php`:

```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );
```

Check logs at: `wp-content/debug.log`

---

## Quick Reference

### Endpoint URLs

| Environment | URL |
|-------------|-----|
| Production | `https://www.jtl-software.com/wp-json/mcp/mcp-adapter-default-server` |

### Plugin Downloads

| Plugin | Download Link | Required For |
|--------|---------------|--------------|
| Abilities API | [v0.4.0](https://github.com/WordPress/abilities-api/archive/refs/tags/v0.4.0.zip) | WordPress 6.8.x only |
| MCP Adapter | [GitHub Releases](https://github.com/WordPress/mcp-adapter/releases/latest) | All versions |
| Readonly Abilities | [v1.0.0](https://github.com/MukitCSTE/wp-readonly-mcp-abilities/releases/download/v1.0.0/mcp-adapter-readonly-abilities-1.0.0.zip) | All versions |

### Required npm Package

The `@automattic/mcp-wordpress-remote` package is downloaded automatically when you configure the AI client - no manual installation required.

---

## Support

For issues or questions:
- MCP Adapter: [GitHub Issues](https://github.com/WordPress/mcp-adapter/issues)
- Readonly Abilities: [GitHub Issues](https://github.com/MukitCSTE/wp-readonly-mcp-abilities/issues)

---

*Last Updated: March 2026*
