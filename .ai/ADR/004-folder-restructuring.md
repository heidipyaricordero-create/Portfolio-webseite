# ADR-004: Folder Restructuring

**Status:** Accepted  
**Date:** 2026-07-30

**Context:** All files were in the project root, making navigation messy.

**Decision:** Move files into subdirectories: html/, css/, js/, images/, documents/. Update all relative paths.

**Consequences:** Cleaner root directory, all HTML paths now use `../` prefix.
