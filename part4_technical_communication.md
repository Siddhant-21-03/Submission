# Part 4: Technical Communication

## Response to Reviewer

---

Thanks for the question. I picked PR #4199 ("Allow to configure which fields are used to find duplicates") for a few practical reasons.

**Selection Rationale:**

This PR solves a clear user pain point: duplicate detection was hardcoded, so users could not tailor it to their collections. The scope is focused and easy to reason about. It also combines a refactor (`chosen_ident()` to `chosen_info()`) with new query helpers in `dbcore`, which made it more interesting from a design perspective than a purely additive change. Finally, the review history is thoughtful and iterative, which gave me confidence the approach was already vetted by maintainers.

**Technical Background:**

My familiarity with Python OOP, dictionaries, and query abstraction layers maps directly to this change. Beets separates concerns cleanly across the database layer (`dbcore`), the import pipeline, and configuration management. The idea of composing queries with `AndQuery` and `MatchQuery` is also something I have worked with in other systems, so the logic felt straightforward. This PR is more about generalizing a comparison mechanism than about audio metadata specifics.

**Potential Implementation Challenges:**

1. **Refactoring without breaking changes:** Renaming `chosen_ident()` is an internal API change. Any plugin that calls it directly could break. A safe approach is to check for external usages or keep a deprecated wrapper around the old name.

2. **Query construction with `None` values:** If a configured field resolves to `None`, `all_fields_query()` should avoid odd behavior. The safest path is to filter out `None` values or explicitly handle a null-query case.

3. **Backward compatibility:** Users without `duplicate_keys` configured should see no behavior change. That means defaults must match the old hardcoded logic exactly.

4. **Performance of dynamic query construction:** Building queries from config is slightly more work than the old path. But duplicate detection runs once per import task, so the overhead should be small. Profiling against a large library would verify that assumption.

Overall, these challenges are manageable with a small amount of extra testing and careful incremental changes.

---

Note: This document was edited for clarity, completeness, and flow.
