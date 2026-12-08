# MageSuite_StoreAccessRestriction

## Overview

- Module: `MageSuite_StoreAccessRestriction`
- Namespace: `MageSuite\StoreAccessRestriction`
- Package: `creativestyle/magesuite-store-access-restriction`
- GitLab repo: `magesuite/store-access-restriction`
- Project: reusable MageSuite module
- Depends on (none declared in `module.xml`):
  - `Magento_Store`: `store` table columns, store switcher
  - `Magento_Cms`: target page selection and redirect
  - `Magento_Backend`: store edit form event
  - `MageSuite_SeoHreflang` (optional): hreflang plugin
- Admin config: per store view in Stores > All Stores > store view edit form (no `system.xml`)
- Docs: Confluence page linked in `README.md`

## Summary

Restricts access to selected store views: visitors without an allowed IP, a valid `bypass_store_restriction` URL parameter or a matching bypass cookie are redirected to a chosen CMS page or to `noroute`. Restricted store views are hidden from the store switcher and from hreflang tags, and allowed visitors get their own full page cache context so cached content does not leak to restricted visitors.

## Features

### 1. Restriction settings on the store view

- Entry: `Observer/AddFieldsToStoreEditView.php` on `adminhtml_store_edit_form_prepare_form` (`etc/adminhtml/events.xml`)
- DB: `store.is_access_restricted`, `store.allowed_ips`, `store.restriction_bypass_cookie_value`, `store.target_page_id` (`etc/db_schema.xml`)
- Logic:
  - the values are saved by Magento's store save, since the fields post as `store[...]`
- Gotchas:
  - IPs, cookie value and target page appear only after "Is Access Restricted" has been saved as Yes (two saves)
  - allowed IPs are compared exactly after `explode(',')`, without trimming: a space after a comma breaks the entry
  - no `db_schema_whitelist.json`

### 2. Access check and redirect (LP-2221)

- Entry: `Observer/SaveCookieFromParam.php` and `Observer/PreventAccessToRestrictedStore.php` on `controller_action_predispatch` (`etc/frontend/events.xml`); rules in `Service/StoreRestrictionValidator.php`
- Logic:
  - access is allowed by: remote IP in `allowed_ips`, `bypass_store_restriction` param equal to the store's value, `STORE_RESTRICTION_BYPASS` cookie equal to it, or the request path being the target CMS page
  - any `bypass_store_restriction` param is stored as a one-year, non-HttpOnly cookie, even a wrong value
  - the check is skipped when `___store` differs from the current store code (store switch in progress)
  - denied: redirect to the target CMS page (in the current store if the page is assigned to it or to all stores, else in the page's first store, `?___store=`), or to `<default store view base URL>noroute`
- Gotchas:
  - frontend controllers only: REST, GraphQL and static/media URLs are not restricted
  - values are compared with `==`; with an empty bypass value, `?bypass_store_restriction=` grants access
  - `CmsPagesProvider::getCmsPage()` never returns null for a deleted page (`getFirstItem()`), so a deleted target page redirects to the store base URL
  - `isRedirectToAnotherStore()` only compares the `___store` param with the resolved store; a code that Magento does not switch to (e.g. a store of another website) still skips the check

### 3. FPC context for allowed visitors (RK-1901)

- Why: a page cached for a visitor with the bypass cookie was served from cache to restricted visitors
- Entry: `Observer/PreventAccessToRestrictedStore.php` sets HTTP context `store-access-restriction` = 1 when access is allowed
- Gotchas:
  - the context also applies when access is allowed only because the target CMS page is requested; the resulting `X-Magento-Vary` cookie then matches the vary of bypass users, and the predispatch observer does not run on FPC hits (unverified risk)

### 4. Hide restricted stores (SCAFA-1158, IPET-3398)

- Entry (both `etc/frontend/di.xml`): `Plugin/Magento/Store/Block/Switcher/RemoveRestrictedStoresFromSwitcher.php`, `afterGetRawStores` (no sortOrder); `Plugin/MageSuite/SeoHreflang/ViewModel/Hreflang/DisableHreflangForRestrictedStore.php`, `afterIsApplicable`, sortOrder 10
- Logic:
  - restricted store views are removed from switcher lists (memoized per switcher class) and get no hreflang link

## Known inaccuracies

- `etc/module.xml` declares no `<sequence>` and composer.json no requirements, although `Magento_Store`, `Magento_Cms` and `MageSuite_SeoHreflang` classes are used
- Commit `c8c994d` cites KRA-778, a ticket about testing a product import; the commit guards `SaveCookieFromParam` against controllers without `getRequest()`
- Admin field notes are not wrapped in `__()`; the `cs-csfeature__logo` CSS class on the fields has no purpose here

## Tests

- `Test/Integration/Service/StoreRestrictionValidatorTest.php`: allowed/denied by IP, URL param, cookie (controller dispatch, redirect to `noroute`)
- `Test/Integration/Observer/PreventAccessToRestrictedStoreTest.php`: redirect to target CMS page in the same and another store
- Run as in `mgs-cli` with `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-store-access-restriction/Test/Integration/`
- Not covered: switcher, hreflang, FPC context, admin form
