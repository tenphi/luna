---
'@tenphi/luna': patch
---

Asked whether memory is available, Luna no longer answers "partially" because one search came back degraded. Its memory guidance described `degraded` as "part of the search was unavailable", so a search for a well-connected person, which normally stops at a traversal bound, was reported to the owner as memory being partly down. Luna now treats `degraded` as a property of that one search: absence still proves nothing, any result means memory is up, and it names what was incomplete instead.
