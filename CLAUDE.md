# WP Disable Posts - AI Assistant Guide

## Repository Overview

**WP Disable Posts** is a simple WordPress plugin that completely disables the built-in WordPress Post Type `post`. This plugin is useful for WordPress installations that only need Pages or custom post types and want to remove all traces of the default Posts functionality.

- **Author**: Tony Kwon
- **Version**: 0.1.1
- **License**: GPLv3
- **Language**: PHP
- **WordPress Compatibility**: 3.0+ (tested up to 3.5, but likely works with modern versions)

## Repository Structure

```
wp-disable-posts/
├── wp-disable-posts.php    # Main plugin file (single class implementation)
├── readme.txt              # WordPress plugin readme
├── license.txt             # GPLv3 license text
└── CLAUDE.md              # This file
```

This is a **single-file plugin** with all functionality contained in `wp-disable-posts.php`.

## Codebase Architecture

### Core Design Pattern

The plugin uses a **single class architecture** with WordPress hooks:

```php
class WP_Disable_Posts {
    public function __construct() {
        // Hooks registered here
    }

    public static function disallow_post_type_post() { }
    public static function remove_post_type_post() { }
    public static function check_post_type() { }
    public static function remove_from_search_filter() { }
}

new WP_Disable_Posts;  // Instantiated at file end
```

### Key Implementation Details

1. **Static Methods**: All hook callbacks are declared as `static` (wp-disable-posts.php:18, 21, 25, 28)
   - This is proper WordPress convention for class-based plugins
   - Reduces memory overhead

2. **Global Variables**: Uses WordPress globals appropriately:
   - `$pagenow` - Current admin page
   - `$wp` - Main WordPress object
   - `$wp_query` - Query object
   - `$menu`, `$submenu` - Admin menu arrays

3. **Hook Usage**:
   - `init` - Redirects admin post-related pages (wp-disable-posts.php:18)
   - `admin_menu` - Removes post menus from sidebar (wp-disable-posts.php:21)
   - `posts_results` - Returns empty array for post queries (wp-disable-posts.php:25)
   - `pre_get_posts` - Excludes posts from search (wp-disable-posts.php:28)

## Functional Behavior

### Admin Side

1. **Redirects** (wp-disable-posts.php:40-54):
   - `edit.php` → Dashboard (without `post_type` parameter)
   - `edit-tags.php` → Dashboard (without `taxonomy` parameter)
   - `post-new.php` → Dashboard (without POST data)
   - Uses `wp_safe_redirect()` with 301 status

2. **Menu Removal** (wp-disable-posts.php:64-105):
   - Searches `$menu` array for "Posts" entry and removes it
   - Removes `edit.php` from `$submenu` array
   - Uses early bailout optimization once items found

### Frontend Side

1. **404 for Post Objects** (wp-disable-posts.php:115-127):
   - Checks SQL queries for `post_type = 'post'`
   - Returns empty array when found
   - Only runs on frontend (not admin or login pages)

2. **Search Filtering** (wp-disable-posts.php:136-151):
   - Uses `pre_get_posts` filter
   - Checks `is_search()` condition (wp-disable-posts.php:138)
   - Removes 'post' from allowed post types
   - Returns modified query object

## Development Workflow

### Making Changes

1. **Test Environment Required**:
   - Need WordPress installation to test
   - Plugin must be activated in WordPress admin
   - Test both admin and frontend functionality

2. **Key Testing Scenarios**:
   - Try accessing `/wp-admin/edit.php` (should redirect)
   - Try accessing `/wp-admin/post-new.php` (should redirect)
   - Verify "Posts" menu is gone from admin sidebar
   - Try accessing existing post URLs (should 404)
   - Perform site search (posts should not appear in results)
   - Ensure custom post types still work

3. **Common Pitfall**: Forgetting to test with `post_type` parameter:
   - `edit.php?post_type=custom` should NOT redirect
   - Only bare `edit.php` should redirect

### Code Style Conventions

- **Indentation**: Tabs (not spaces)
- **Brace Style**: Opening brace on same line for methods
- **Comments**: PHPDoc style for methods (wp-disable-posts.php:32-38)
- **Array Access**: Uses `array_key_exists()` for safety (wp-disable-posts.php:48, 144)
- **String Comparison**: Uses strict `===` and `!==` (wp-disable-posts.php:119, 120, 121)
- **Early Returns**: Uses guard clauses (wp-disable-posts.php:138-140)

### WordPress-Specific Patterns

1. **Hook Callbacks**: Always use static methods when registering in `__construct()`
2. **Redirection**: Use `wp_safe_redirect()` with `exit` after
3. **Query Modification**: Return the query object from filters
4. **Conditional Execution**: Check `is_admin()`, `is_search()` etc before processing

## Git Workflow

### Branch Strategy

- **Main Branch**: Production-ready code
- **Feature Branches**: Use `claude/` prefix for AI-generated changes
  - Current: `claude/claude-md-mihjudymtg65yxre-01EjFeQuZr5BxyYuKWCjbCiQ`

### Commit Message Style

Based on repository history:
- Use concise, descriptive messages
- Reference issue numbers if applicable
- Examples from history:
  - "bug fix" (e51bad9)
  - "is_search check is needed" (ca82e84)
  - "Declare methods called statically from hooks as static." (28bdf9b)

### Pushing Changes

```bash
git push -u origin <branch-name>
```

- Always use `-u` flag for new branches
- Retry up to 4 times with exponential backoff on network errors
- Branch names must start with `claude/` for AI-generated work

## Common Development Tasks

### Adding New Hook

1. Register in `__construct()` using `add_action()` or `add_filter()`
2. Create static method for callback
3. Add PHPDoc comment explaining purpose
4. Consider context (admin vs frontend)

### Modifying Redirect Logic

- Edit `disallow_post_type_post()` method (wp-disable-posts.php:40)
- Check `$pagenow` for page identification
- Verify `$_GET` and `$_POST` parameters
- Always call `exit` after `wp_safe_redirect()`

### Updating Menu Removal

- Edit `remove_post_type_post()` method (wp-disable-posts.php:64)
- Loop through `$menu` and `$submenu` globals
- Use early bailout pattern for efficiency

### Changing Frontend Behavior

- Edit `check_post_type()` for SQL-level filtering (wp-disable-posts.php:115)
- Edit `remove_from_search_filter()` for search results (wp-disable-posts.php:136)
- Remember: Only runs when `!is_admin()` and not login page (wp-disable-posts.php:23)

## Important Considerations

### WordPress Version Compatibility

- Plugin uses core WordPress functions that have been stable for years
- Should work with WordPress 3.0+ through current versions
- No deprecated function usage detected

### Performance Implications

- Minimal performance impact:
  - Static methods reduce memory
  - Early bailout patterns prevent unnecessary loops
  - Hooks only registered when needed

### Multisite Considerations

- Plugin can be network-activated
- Will disable posts on all sites in network
- No site-specific configuration

### Edge Cases

1. **Custom Post Types**: Plugin respects the `post_type` parameter
   - Custom post types continue to work normally
   - Only affects built-in 'post' type

2. **Existing Post Data**:
   - Posts remain in database
   - Simply hidden from frontend and admin
   - Reversible by deactivating plugin

3. **Search Behavior** (wp-disable-posts.php:136):
   - Only filters search queries (`is_search()` check)
   - Regular archive queries not affected
   - Uses `get_post_types()` to build safe list

## Version History

Key milestones from git history:

- **06fd92f**: Initial import
- **acd810c**: Hide post type on frontend, remove from search
- **28bdf9b**: Declare methods as static (important fix)
- **f4e8455**: Always attach to `pre_get_posts`, can't use `is_search` when adding filters
- **ca82e84**: Added `is_search` check
- **e51bad9**: Bug fix
- **d552858**: Latest update

## Testing Checklist

When making changes, verify:

- [ ] Admin redirects work for `edit.php`, `post-new.php`, `edit-tags.php`
- [ ] Admin redirects don't affect custom post types
- [ ] "Posts" menu is removed from admin sidebar
- [ ] Category and Tag menus are removed
- [ ] Existing post URLs return 404 on frontend
- [ ] Posts don't appear in search results
- [ ] Custom post types still work normally
- [ ] Plugin doesn't break WordPress admin
- [ ] No PHP errors or warnings

## Resources

- **Main Plugin File**: `wp-disable-posts.php`
- **WordPress Codex**: https://codex.wordpress.org/
- **WordPress Plugin Handbook**: https://developer.wordpress.org/plugins/
- **Hook Reference**: https://developer.wordpress.org/reference/

## Quick Reference: Key Line Numbers

Critical code locations for AI assistants:

- Class definition: wp-disable-posts.php:11-152
- Hook registration: wp-disable-posts.php:13-29
- Admin redirects: wp-disable-posts.php:40-54
- Menu removal: wp-disable-posts.php:64-105
- Frontend filtering: wp-disable-posts.php:115-127
- Search filtering: wp-disable-posts.php:136-151
- Plugin instantiation: wp-disable-posts.php:154

---

*Last updated: 2025-11-27*
*This document is maintained for AI coding assistants to understand the codebase structure and development practices.*
