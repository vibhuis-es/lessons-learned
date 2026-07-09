---
name: lessons-learned-db
description: Use when writing database queries, accessing collections/tables, converting IDs, or paginating data. Contains production bugs and rules for the data layer.
---

# Lessons Learned — Database

> Example entries below are from a MongoDB/Atlas app. Adapt the rules to your own datastore
> and replace the specifics with your own incidents.

## Quick Reference

| # | Rule |
|---|------|
| 1 | Always project fields on large collections — never fetch full docs |
| 2 | Slice ID list to page size before `$in` — never send thousands of IDs |
| 3 | Rarely-queried DB endpoints need a retry loop (stale connections) |
| 4 | Wrap each ID conversion in try/except — one bad ID must not 500 the request |

---

## Full Entries

### 1. Always project fields on large collections

**Bug:** Documents in a large collection contained heavy embedded data — enriched analysis, scraped content, images. Fetching 50 full docs caused the database to close the connection mid-transfer (500 error).

**Rule:** Any query on a large collection MUST include a projection. Only fetch fields you actually use.

```python
# ❌ BAD
cursor = collection.find({"_id": {"$in": page_ids}})

# ✅ GOOD
projection = {"name": 1, "title": 1, "contact_info": 1, "address": 1, "city": 1, "state": 1}
cursor = collection.find({"_id": {"$in": page_ids}}, projection)
```

---

### 2. Slice ID list to page size before $in

**Bug:** A saved segment stored 3205 record IDs. Every paginated request sent all 3205 in a `$in` query — the database timed out on every page load regardless of `limit`.

**Rule:** When paginating pre-known IDs, slice first then query. `skip()/limit()` on a massive `$in` still sends all IDs to the database on every request.

```python
# ❌ BAD — sends 3205 IDs on every page
all_ids = [ObjectId(p) for p in record_ids]
cursor = collection.find({"_id": {"$in": all_ids}}).skip(skip).limit(limit)

# ✅ GOOD — only 50 IDs per page go to the database
page_ids = [ObjectId(p) for p in record_ids[skip:skip + limit]]
cursor = collection.find({"_id": {"$in": page_ids}})
# Use len(record_ids) for total_count — no count query needed
```

---

### 3. Retry loop for rarely-queried databases

**Bug:** A secondary database is queried far less frequently than the primary one. Its pool connections go stale — the server closes them. Driver-level `retryReads` alone doesn't help when the entire pool to a shard is stale.

**Rule:** Any new endpoint querying a rarely-hit database needs an application-level retry loop. Also apply rule #1 (projection) to reduce data transfer.

```python
for attempt in range(3):
    try:
        results = await collection.find(query, projection).to_list(length=limit)
        break
    except Exception:
        if attempt == 2:
            raise
        await asyncio.sleep(0.3 * (attempt + 1))
```

---

### 4. Wrap each ID conversion in try/except

**Bug:** A single malformed ID in a segment's ID list caused `ObjectId()` to raise, returning 500 for all 3205 records on the page.

**Rule:** Never convert a whole list of external IDs in a list comprehension without guarding. Wrap per-ID, skip and log bad ones.

```python
# ❌ BAD — one bad ID crashes everything
ids = [ObjectId(p) for p in raw_ids]

# ✅ GOOD
ids = []
for rid in raw_ids:
    try:
        ids.append(ObjectId(rid) if isinstance(rid, str) else rid)
    except Exception:
        logger.warning(f"Skipping invalid id: {rid}")
```
