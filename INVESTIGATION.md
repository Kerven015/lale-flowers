# Investigation Report

## Verified Findings

1. **Stock Management Race Conditions (Confirmed)**: The `moveStock` function lacks row locking (`FOR UPDATE`) when checking product stock. This could lead to data inconsistency during concurrent inventory updates (e.g., restoring cancelled order while another order is being placed).

2. **Backend Tests / Database role (Confirmed)**: The test suite fails due to the missing PostgreSQL role `lale_test`. This is a configuration requirement not present in the current environment.

3. **Category Management (Partially Confirmed)**:
    - The code uses hardcoded categories like 'roses' in some places, though the category management system itself is dynamic.
    - Need to ensure that built-in categories cannot be deleted without re-mapping the products first, although the current implementation does prevent deleting non-empty categories.

4. **Frontend Architecture (`AdminProducts.jsx`) (Not verified as issue, but as improvement opportunity)**: `AdminProducts.jsx` is large, refactoring it will improve maintainability.

5. **Security (Verified)**: 
    - Session management is robust (HttpOnly, Secure, SameSite, path-specific cookies).
    - File uploads are secure (random filenames, content validation, path traversal prevented).
    - CSRF protection is implemented via `X-Lale` header.

## Action Plan

1. **Phase 2.1**: Update `moveStock` to use `FOR UPDATE` to lock product rows.
2. **Phase 2.3**: Resolve the `lale_test` role issue by adjusting test helpers to use the current user if possible or documenting how to set up `lale_test`.
3. **Phase 3.1**: Refactor `AdminProducts.jsx` into smaller, logically separated components.
4. **Phase 4-7**: Address identified minor improvements in security, performance, and code quality.

## Next Steps

1. Implement `SELECT FOR UPDATE` in `moveStock`.
2. Fix backend tests by making the database role configurable or adjusting how test databases are created.
3. Refactor `AdminProducts.jsx`.
