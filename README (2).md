# 🗑️ When Deletion Doesn’t Mean Disappearance

### Investigating Inconsistent Data Deletion Across API Endpoints

**By Swaroop Patil**

![Topic](https://img.shields.io/badge/topic-API%20security-blue)
![Type](https://img.shields.io/badge/type-research%20write--up-purple)
![Examples](https://img.shields.io/badge/examples-illustrative-orange)

> [!NOTE]
> The requests and names below are illustrative. They show a class of bug and do not describe any specific product.

---

## 📑 Contents

- [You clicked delete. Did it happen?](#-you-clicked-delete-did-it-happen)
- [Why this matters](#-why-this-matters)
- [One picture, many doors](#-one-picture-many-doors)
- [The experiment](#-the-experiment)
- [Bug or just a cache?](#-bug-or-just-a-cache)
- [Why this can happen](#-why-this-can-happen)
- [Automate the test](#-automate-the-test)
- [Fixing it](#-fixing-it)
- [Reporting it responsibly](#-reporting-it-responsibly)
- [Takeaway](#-takeaway)

---

## 🤔 You clicked delete. Did it happen?

You remove a profile photo. The page refreshes, the placeholder avatar appears, and you move on.

But an application often has **more than one way** to fetch the same picture. *What if only one of them got the message?*

<img width="1272" height="721" alt="Deleting through the web route leaves the old image available through the API route" src="https://github.com/user-attachments/assets/008df6b3-bb43-43d5-b533-b3549bc72c4f" />

## 🚨 Why this matters

A profile photo can show a face, a child, a home or a workplace. People remove one for many reasons: it was the wrong file, they changed jobs, or someone is harassing them.

In each case the intent is the same: **others should stop seeing it.** If another route still serves the old picture, the interface has given the user false confidence. They have no reason to report it or follow up.

> [!IMPORTANT]
> Severity depends on **who can still fetch the image**.

| Question to ask | Why it matters |
| --- | --- |
| Can only the owner retrieve it, or other users too? | Shows who is exposed |
| Does the requester need to be signed in? | Shows how open the access is |
| Does it disappear after a few minutes, or persist? | Separates delay from failure |
| Is it shown in ordinary screens, or only through a hand-built request? | Shows how easily it is seen |

## 🚪 One picture, many doors

A single upload can end up in several places. The web app may read from one path while the public API reads from another. **Deletion has to reach all of them.**

```mermaid
flowchart LR
    U[📤 One upload] --> O[Original file]
    U --> P[Resized previews]
    U --> C[Cache entry]
    U --> D[CDN copy]
```

## 🧪 The experiment

> [!WARNING]
> Use only test accounts that you own, on systems where you have permission to test.

**Step 1: Save a baseline.** Upload a harmless test image and fetch it through every route you can find.

```http
GET /web/pictures/{picture_ref}        -> 200 OK
GET /api/users/{user_id}/avatar        -> 200 OK
```

**Step 2: Delete through one route.**

```http
DELETE /web/pictures/{picture_ref}     -> 200 OK
```

**Step 3: Ask every route again.**

```http
GET /web/pictures/{picture_ref}        -> 404 Not Found
GET /api/users/{user_id}/avatar        -> 200 OK   (old image!)
```

<details>
<summary><b>🤔 Stop and guess: is the image deleted? (click to reveal)</b></summary>
<br>

One door says **yes**. The other hands it to you.

</details>

### 🔄 Flip the order

Now upload again and delete through the API first. In this example, both routes stop serving the image.

| Delete through | Web route afterwards | API route afterwards |
| --- | :---: | :---: |
| Web route | ✅ Gone | ❌ **Still served** |
| API route | ✅ Gone | ✅ Gone |

This asymmetry is the most useful clue. It suggests the two delete paths do different amounts of cleanup, although black-box testing cannot prove why.

<img width="1272" height="721" alt="Test matrix comparing both delete orders" src="https://github.com/user-attachments/assets/4732a1b1-ea01-4d25-a1a2-054e7b7c08cd" />

## 🧊 Bug or just a cache?

One stale response is not enough. Caches often keep images for a while by design, so rule that out before drawing conclusions.

1. Record the response headers, especially `Cache-Control`, `Age` and `ETag`.
2. Repeat the request from a second test account in a clean browser session.
3. Retry after the stated cache lifetime, then again a day later.
4. Compare file hashes, so you know it is the same image and not a placeholder.

```bash
curl -s -D headers.txt -o after.jpg \
  -H "Authorization: Bearer $TEST_TOKEN" \
  http://localhost:8000/api/users/123/avatar
sha256sum before.jpg after.jpg
```

> [!TIP]
> Matching hashes long after deletion are much stronger evidence than a picture that merely looks familiar.

## 🔍 Why this can happen

*These are hypotheses, not findings:*

- One handler deletes a file but leaves a second copy or database reference.
- A cache is not invalidated.
- Two services own separate copies and only one is told about the deletion.

## 🤖 Automate the test

```python
import requests

BASE = "http://localhost:8000"  # your own lab app

def check_deletion(session, delete_path, read_paths):
    session.delete(BASE + delete_path, timeout=10).raise_for_status()
    for path in read_paths:
        r = session.get(BASE + path, timeout=10)
        verdict = "STILL SERVED" if r.ok else "gone"
        print(f"{path}: {r.status_code} {verdict}")
```

> [!CAUTION]
> A `200` can also be a default placeholder, so compare the image itself before calling it a bug. Check from a second test account and again after cache lifetimes expire.

## 🔧 Fixing it

- [ ] Send every delete request through one shared deletion service.
- [ ] Remove or invalidate originals, previews, references and caches.
- [ ] Add a regression test for every delete route against every read route.
- [ ] Return plain error messages that reveal no storage internals.

### 🏗️ A pattern worth designing for

Treat deletion as one operation that every entry point calls. The sketch below is simplified.

```python
def delete_avatar(user_id):
    avatar = db.get_avatar(user_id)
    db.mark_deleted(avatar.id)          # reads stop serving it at once
    queue.publish("purge_avatar", avatar.id)

def purge_avatar(avatar_id):            # safe to retry
    for key in storage.keys_for(avatar_id):
        storage.delete(key)
        cdn.purge(key)
    cache.invalidate(avatar_id)
```

The order matters. **Blocking reads first** protects the user even if the cleanup job is slow or fails. Every read path must check that flag.

## 📬 Reporting it responsibly

A useful report lets someone else reproduce the problem quickly:

- State the expected and actual behavior in one sentence each.
- List the exact steps, using only your own test accounts.
- Show both delete orders, because the difference narrows the search.
- Describe the impact you observed, and label guesses as guesses.
- Keep details private until the vendor agrees to disclosure.

## 🎯 Takeaway

> **A successful delete response tells you one operation finished. It does not tell you the data is gone.**

Next time you test a delete button, go looking for the other doors. 🚪
