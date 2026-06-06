**Storage Flow**
When the website’s **Share link** button is pressed:

1. The web app creates a frozen availability snapshot containing:
   - Selected dates
   - Start and end hours
   - Available slot indexes
   - Busy slot indexes
   - Creator timezone

2. It sends the snapshot to the authenticated API endpoint:

```text
POST /availability-shares
```

3. The API inserts one row into Supabase’s `public.availability_shares` table.

The row contains:

| Column | Stored value |
|---|---|
| `id` | Random UUID identifying the database row |
| `user_id` | Owner’s Supabase user ID |
| `token_hash` | SHA-256 hash of the public URL token |
| `snapshot` | Frozen availability data as JSON |
| `first_name` | Creator’s first name at the time of sharing |
| `creator_timezone` | Browser timezone |
| `created_at` | Creation timestamp |
| `expires_at` | Creation time plus seven days |

The snapshot is frozen. Changing your availability later does **not** update an existing shared link.

Task titles and other task details are not stored in the share. However, the snapshot does expose which hourly blocks are busy.

Implementation: [availability_shares.py](/Users/ayman/projects/sway/apps/api/api/availability_shares.py:72)  
Schema: [schema.sql](/Users/ayman/projects/sway/supabase/schema.sql:92)

**How The URL Is Generated**
The API generates a cryptographically random token:

```python
token = secrets.token_urlsafe(32)
```

This normally produces a roughly 43-character URL-safe token. The resulting URL is:

```text
{WEB_PUBLIC_URL}/availability/share/{token}
```

For example:

```text
https://sway.example.com/availability/share/A_LONG_RANDOM_TOKEN
```

`WEB_PUBLIC_URL` comes from the API environment configuration. It defaults to `http://localhost:3000` during local development.

The raw token is returned in the URL but is **not stored in Supabase**. Only this hash is stored:

```python
sha256(token)
```

When someone opens the link, the API hashes the URL token and searches for the matching hash. Therefore, someone with database access cannot directly reconstruct all active public URLs from the stored values.

**Expiration And Deletion**
Each share expires after exactly seven days:

```python
SHARE_LIFETIME = timedelta(days=7)
```

Expired shares cannot be opened because the API only returns rows where:

```text
expires_at > current time
```

Deletion is partially implemented through lazy cleanup:

- Every time someone creates a share, all expired shares are deleted.
- Every time someone opens a share, all expired shares are deleted.
- Each user is limited to 50 active shares. Older active shares beyond that limit are deleted.
- Deleting a user account also deletes all their shares through `ON DELETE CASCADE`.

There is **not currently a guaranteed periodic cleanup job configured by the repository**. The schema contains an optional daily `pg_cron` cleanup command, but it is commented out:

```sql
-- select cron.schedule(...)
```

So, unless that cron job was manually enabled in the deployed Supabase project:

- Expired links stop working immediately after expiration.
- Expired database rows remain until another share is created/opened.
- If there is no share traffic, expired rows could remain indefinitely.

The current lazy cleanup is acceptable for a small app, but enabling the daily Supabase cron job would provide more predictable deletion. Whether it is already enabled in your deployed Supabase project cannot be determined from the repository alone.