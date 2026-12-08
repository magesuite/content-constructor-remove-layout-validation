# MageSuite_ContentConstructorRemoveLayoutValidation

## Overview

- Module: `MageSuite_ContentConstructorRemoveLayoutValidation`
- Namespace: `MageSuite\ContentConstructorRemoveLayoutValidation`
- Package: `creativestyle/magesuite-content-constructor-remove-layout-validation`
- GitLab repo: `magesuite/content-constructor-remove-layout-validation`
- Project: reusable MageSuite module
- Depends on:
  - `MageSuite_ContentConstructorAdmin`: declared in `module.xml`, no class of it is used
  - `Magento_Catalog` (not declared): the plugged backend model

## Summary

Turns off the custom layout update validation that Magento 2.3.4 added to products and categories ("Custom layout update text cannot be changed, only removed"), so `layout_update_xml` / `custom_layout_update` values can be changed freely again. It was introduced because Content Constructor used to store its content in `layout_update_xml`. The module is a single global `around` plugin with no configuration.

## Features

### 1. Disabled custom layout update validation

- Why: Content Constructor saved components as layout XML in `layout_update_xml`, which the 2.3.4 validation rejected on every change
- Entry: `Plugin/Catalog/Model/Attribute/Backend/Customlayoutupdate/DisableValidation.php`, `aroundValidate` on `Magento\Catalog\Model\Attribute\Backend\Customlayoutupdate`, global `etc/di.xml`, sortOrder 1
- Logic:
  - always returns `true` without calling `$proceed`
- Gotchas:
  - also covers `Customlayoutupdate::beforeSave()`, which calls `$this->validate()`; the call runs on the interceptor, so the plugin applies there too
  - skipping `$proceed` also skips `AbstractBackend::validate()` (required and unique checks) for these attributes
  - applies to every product and category save in every area (admin, import, REST), not only to Content Constructor saves
  - it removes a Magento security hardening: admin users can again store arbitrary layout XML on products and categories
  - Content Constructor now stores product and category content in the `content_constructor_content` attribute (`MageSuite\ContentConstructorAdmin\Setup\Patch\Data\AddContentConstructorContentAttribute`); only brands still use `layout_update_xml`, and brand attributes do not use this backend model. Whether this module is still needed is unclear

## Known inaccuracies

- `etc/module.xml` sequences `MageSuite_ContentConstructorAdmin`, but the plugin targets `Magento_Catalog`, which is not declared
- `README.md` holds only a Confluence link

## Tests

- None
