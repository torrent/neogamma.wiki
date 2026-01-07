# Fixing dat file detection in PukiWiki (PHP 8.3)

## Problem

Under PHP 8.3, the plugin failed to detect `.dat` files correctly when the variable was undefined or null.

## Cause

The code assumed the variable was always set. In PHP 8.3, accessing an undefined variable or array key triggers a warning.

## Fix

Added an explicit check using `isset()` or default values to ensure compatibility.

```php
if (!isset($vars['dat']) || $vars['dat'] === '') {
    $vars['dat'] = 'default.dat';
}
