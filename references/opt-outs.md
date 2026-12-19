# Checking opt-outs before email

Run this check before you draft or send any email to a person, and before you build or
publish a campaign. Leave out everyone who has opted out, even if the user named them.

## Where Clarify records an opt-out

When someone clicks the unsubscribe link in a campaign email, Clarify stamps that email
address on their person record with `unsubscribed_at`, in `person.channel_metadata.items[]`.
The opt-out covers the whole workspace: it ends that person's running campaigns, and later
campaign emails to that address don't send. It belongs to that one address, not the whole
person. There is no separate do-not-contact field or suppression list to check.

## The check

Run **query-data** with entity `person`, filtering on the recipients' person IDs. To check
addresses instead, drop the `_id` filter and add `AND LOWER(item->>'value') IN (...)` inside
the `EXISTS`.

```sql
SELECT person._id, person.name, person.channel_metadata
FROM person
WHERE person._id IN ('<person id>', '<person id>')
  AND EXISTS (
    SELECT 1 FROM jsonb_array_elements(person.channel_metadata->'items') AS item
    WHERE item->>'type' = 'email' AND item->>'unsubscribed_at' IS NOT NULL
  )
```

Any row returned has opted out on the address whose entry has `unsubscribed_at` set. Don't
email that address, and leave the person out of the campaign audience altogether. This is
stricter than Clarify's own campaign check, which looks only at the primary address, on
purpose: someone who opted out on any address has asked not to be contacted.

- **Campaign audiences.** Get the person IDs from the people you picked, or from
  **get-campaign-recipients** on the draft campaign, which lists who it will enroll before it
  is enabled. Then rebuild the audience without the people who opted out: pass the rest as
  `recipient_ids`, use a list that leaves them out, or take them off with
  `remove_recipient_ids` on **update-campaign** (not available when the campaign
  auto-enrolls from its list).
- **One email** (**create-email-draft** or **send-email**). Check each to, cc, and bcc
  address. Neither tool checks opt-outs for you.

## Tell the user

Name everyone you left out and why: "Left out 3 people who unsubscribed from earlier
campaigns: Ana Ruiz (ana@acme.com, Sep 14), ...". Don't email them, even if asked to; tell
the user the person opted out.

## If the check can't run

If query-data rejects the query or `channel_metadata` isn't readable, say you couldn't
check opt-outs. Then look for `status: "unsubscribed"` with **get-campaign-recipients** on
the user's recent campaigns (from **get-campaigns**). That only covers those campaigns, so
ask the user to confirm the audience leaves out anyone who has opted out before you go on.
