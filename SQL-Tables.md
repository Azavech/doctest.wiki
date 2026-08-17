## Overview

```mermaid
erDiagram
    folder ||--o{ folder : "contains"
    folder ||--o{ comic : "holds"
    comic ||--o{ comic_tag : "tagged"
    tag ||--o{ comic_tag : "applied"
    comic ||--o{ ingestion_status : "imported as"

    folder {
        id uuid PK "gen_random_uuid()"
        user_id uuid "no FK - separate database"
        parent_id uuid FK "nullable - null = root folder"
        name text
        creation_date timestamptz "now()"
        modification_date timestamptz "now()"
        deletion_date timestamptz "nullable"
    }

    comic {
        id uuid PK "gen_random_uuid()"
        user_id uuid "no FK"
        folder_id uuid FK "composite with user_id"
        title text
        series text "nullable"
        series_number numeric "nullable - numeric(6,2), fractional"
        publication_year integer "nullable"
        publication_month integer "nullable - CHECK 1-12"
        publication_day integer "nullable - CHECK 1-31"
        page_count integer "set at ingest"
        current_page integer "nullable - reading progress"
        creation_date timestamptz "now()"
        modification_date timestamptz "now()"
        deletion_date timestamptz "nullable"
    }

    tag {
        id uuid PK "gen_random_uuid()"
        user_id uuid "no FK"
        name text UK "unique per user, live rows only"
        creation_date timestamptz "now()"
        modification_date timestamptz "now()"
        deletion_date timestamptz "nullable"
    }

    comic_tag {
        id uuid PK "gen_random_uuid()"
        comic_id uuid FK "unique with tag_id, live rows only"
        tag_id uuid FK "unique with comic_id, live rows only"
        creation_date timestamptz "now()"
        modification_date timestamptz "now()"
        deletion_date timestamptz "nullable"
    }

    ingestion_status {
        id uuid PK "gen_random_uuid()"
        status text "pending, processing, completed, failed"
        filename text "as uploaded"
        comic_id uuid FK "nullable - null until the record exists"
        completion_note text "nullable - failure detail"
        creation_date timestamptz "now()"
        modification_date timestamptz "now()"
        deletion_date timestamptz "nullable"
    }
```

## folder

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Type</th>
      <th align="center">Null</th>
      <th>Default</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td><code>uuid</code></td>
      <td align="center">no</td>
      <td><code>gen_random_uuid()</code></td>
      <td>primary key</td>
    </tr>
    <tr>
      <td><code>user_id</code></td>
      <td><code>uuid</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td>no FK — <code>yc-identity</code> is a separate database</td>
    </tr>
    <tr>
      <td><code>parent_id</code></td>
      <td><code>uuid</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td>FK &rarr; <code>folder.id</code>; <strong>null = the root folder</strong></td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td><code>text</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td></td>
    </tr>
    <tr>
      <td><code>creation_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">no</td>
      <td><code>now()</code></td>
      <td></td>
    </tr>
    <tr>
      <td><code>modification_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">no</td>
      <td><code>now()</code></td>
      <td>initialised to <code>creation_date</code></td>
    </tr>
    <tr>
      <td><code>deletion_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td></td>
    </tr>
  </tbody>
</table>

- **unique** `(id, user_id)` — the composite-FK target for `comic`.
- **unique** `(user_id) where parent_id is null and deletion_date is null` — one root folder per user.

## comic

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Type</th>
      <th align="center">Null</th>
      <th>Default</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td><code>uuid</code></td>
      <td align="center">no</td>
      <td><code>gen_random_uuid()</code></td>
      <td>primary key</td>
    </tr>
    <tr>
      <td><code>user_id</code></td>
      <td><code>uuid</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td>no FK</td>
    </tr>
    <tr>
      <td><code>folder_id</code></td>
      <td><code>uuid</code></td>
      <td align="center"><strong>no</strong></td>
      <td>—</td>
      <td>composite FK <code>(folder_id, user_id)</code> &rarr; <code>folder(id, user_id)</code></td>
    </tr>
    <tr>
      <td><code>title</code></td>
      <td><code>text</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td></td>
    </tr>
    <tr>
      <td><code>series</code></td>
      <td><code>text</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td>series name</td>
    </tr>
    <tr>
      <td><code>series_number</code></td>
      <td><code>numeric(6,2)</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td>issue position; fractional on purpose</td>
    </tr>
    <tr>
      <td><code>publication_year</code></td>
      <td><code>integer</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td>the parution year</td>
    </tr>
    <tr>
      <td><code>publication_month</code></td>
      <td><code>integer</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td>CHECK 1–12; requires the year</td>
    </tr>
    <tr>
      <td><code>publication_day</code></td>
      <td><code>integer</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td>CHECK 1–31; requires the month</td>
    </tr>
    <tr>
      <td><code>page_count</code></td>
      <td><code>integer</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td>set at ingest</td>
    </tr>
    <tr>
      <td><code>current_page</code></td>
      <td><code>integer</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td>reading progress; no history</td>
    </tr>
    <tr>
      <td><code>creation_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">no</td>
      <td><code>now()</code></td>
      <td></td>
    </tr>
    <tr>
      <td><code>modification_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">no</td>
      <td><code>now()</code></td>
      <td>initialised to <code>creation_date</code></td>
    </tr>
    <tr>
      <td><code>deletion_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td></td>
    </tr>
  </tbody>
</table>

- **`folder_id` is not null** — every comic lives in a folder, the root one at minimum.
- **No unique on `(folder_id, title)`** — many comics in one folder is the intended effect.

### Publication precision

<table>
  <thead>
    <tr>
      <th>Known</th>
      <th><code>publication_year</code></th>
      <th><code>publication_month</code></th>
      <th><code>publication_day</code></th>
    </tr>
  </thead>
  <tbody>
    <tr><td>exact date</td><td>set</td><td>set</td><td>set</td></tr>
    <tr><td>month and year</td><td>set</td><td>set</td><td>null</td></tr>
    <tr><td>year only</td><td>set</td><td>null</td><td>null</td></tr>
    <tr><td>nothing</td><td>null</td><td>null</td><td>null</td></tr>
  </tbody>
</table>

CHECKs that make an incoherent combination impossible:

- `publication_month is null or publication_month between 1 and 12`
- `publication_day is null or publication_day between 1 and 31`
- `publication_month is null or publication_year is not null`
- `publication_day is null or publication_month is not null`

## tag

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Type</th>
      <th align="center">Null</th>
      <th>Default</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td><code>uuid</code></td>
      <td align="center">no</td>
      <td><code>gen_random_uuid()</code></td>
      <td>primary key</td>
    </tr>
    <tr>
      <td><code>user_id</code></td>
      <td><code>uuid</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td>no FK</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td><code>text</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td></td>
    </tr>
    <tr>
      <td><code>creation_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">no</td>
      <td><code>now()</code></td>
      <td></td>
    </tr>
    <tr>
      <td><code>modification_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">no</td>
      <td><code>now()</code></td>
      <td>initialised to <code>creation_date</code></td>
    </tr>
    <tr>
      <td><code>deletion_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td></td>
    </tr>
  </tbody>
</table>

- **unique** `(user_id, name) where deletion_date is null` — get-or-create by name.

## comic_tag

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Type</th>
      <th align="center">Null</th>
      <th>Default</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td><code>uuid</code></td>
      <td align="center">no</td>
      <td><code>gen_random_uuid()</code></td>
      <td>primary key</td>
    </tr>
    <tr>
      <td><code>comic_id</code></td>
      <td><code>uuid</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td>FK &rarr; <code>comic.id</code></td>
    </tr>
    <tr>
      <td><code>tag_id</code></td>
      <td><code>uuid</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td>FK &rarr; <code>tag.id</code></td>
    </tr>
    <tr>
      <td><code>creation_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">no</td>
      <td><code>now()</code></td>
      <td></td>
    </tr>
    <tr>
      <td><code>modification_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">no</td>
      <td><code>now()</code></td>
      <td>initialised to <code>creation_date</code></td>
    </tr>
    <tr>
      <td><code>deletion_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td></td>
    </tr>
  </tbody>
</table>

- **unique** `(comic_id, tag_id) where deletion_date is null`.

## ingestion_status

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Type</th>
      <th align="center">Null</th>
      <th>Default</th>
      <th>Notes</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td><code>uuid</code></td>
      <td align="center">no</td>
      <td><code>gen_random_uuid()</code></td>
      <td>primary key</td>
    </tr>
    <tr>
      <td><code>status</code></td>
      <td><code>text</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td>CHECK <code>pending</code> | <code>processing</code> | <code>completed</code> | <code>failed</code></td>
    </tr>
    <tr>
      <td><code>filename</code></td>
      <td><code>text</code></td>
      <td align="center">no</td>
      <td>—</td>
      <td>as uploaded</td>
    </tr>
    <tr>
      <td><code>comic_id</code></td>
      <td><code>uuid</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td>FK &rarr; <code>comic.id</code>; null until the record exists</td>
    </tr>
    <tr>
      <td><code>completion_note</code></td>
      <td><code>text</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td>failure detail</td>
    </tr>
    <tr>
      <td><code>creation_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">no</td>
      <td><code>now()</code></td>
      <td></td>
    </tr>
    <tr>
      <td><code>modification_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">no</td>
      <td><code>now()</code></td>
      <td>initialised to <code>creation_date</code></td>
    </tr>
    <tr>
      <td><code>deletion_date</code></td>
      <td><code>timestamptz</code></td>
      <td align="center">yes</td>
      <td>—</td>
      <td></td>
    </tr>
  </tbody>
</table>
