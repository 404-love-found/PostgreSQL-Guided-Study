# PostgreSQL Guided Study v3 — Text outline

> Auto-generated from `PostgreSQL-Guided-Study-v3.xmind` for reading and searching on GitHub. The .xmind file is the source of truth.

## Contents

- [00  Concept map](#00--concept-map)
- [01  Keys](#01--keys)
- [02  Design & joins](#02--design--joins)
- [03  Delete rules](#03--delete-rules)
- [04  Example · JOIN](#04--example--join)
- [05  Example · DELETE](#05--example--delete)

## 00  Concept map

**PostgreSQL / Foreign keys**

> This map shows how the ideas connect. Sheets 01–03 explain each idea with plain statements, a code example and a table diagram placed directly under it. Sheets 04–05 work through two complete SQL examples.
>
> Main idea: foreign keys keep references between rows valid, and joins follow those references to retrieve related data.
>
> The two lower branches show two possible outcomes of deleting a parent row. Sheet 03 compares all five delete actions.

- Normalization / Reduce redundancy
- Primary key / Identify one row
- Logical key / Look up business data
- One-to-many / One parent, many children
- JOIN … ON / Match related rows
- ON DELETE / Handle parent deletion
- CASCADE / Delete matching children
- SET NULL / Clear the reference
- Reading order     01–03  Concepts     →     04–05  SQL practice

**Relationships**

- Normalization / Reduce redundancy —often uses→ Primary key / Identify one row
- Logical key / Look up business data —can serve as→ Primary key / Identify one row
- Normalization / Reduce redundancy —can reveal→ One-to-many / One parent, many children
- One-to-many / One parent, many children —child stores→ PostgreSQL / Foreign keys
- PostgreSQL / Foreign keys —often references→ Primary key / Identify one row
- PostgreSQL / Foreign keys —guides matching→ JOIN … ON / Match related rows
- PostgreSQL / Foreign keys —can specify→ ON DELETE / Handle parent deletion
- ON DELETE / Handle parent deletion —delete rows→ CASCADE / Delete matching children
- ON DELETE / Handle parent deletion —keep rows→ SET NULL / Clear the reference

## 01  Keys

**01   Keys / Row identity**

> Study the branches from top to bottom. Each key shows its statements first, then a code example, then a diagram of the resulting table. Key points repeats the main facts as plain statements.
>
> Source slides · 15 Dec 2026  
> 15.42.25   Three Kinds of Keys  
> 15.46.23   Primary Key Rules  
> 15.49.12   Foreign Keys
>
> Read each branch in order. Purpose explains the role, Rule states the requirement, and Design gives a practical choice. The four code blocks run from top to bottom in an empty database. Two INSERT statements are rejected on purpose. The worked example follows on sheet 04.

- Primary key
  > A table can have at most one primary key constraint. A composite primary key uses several columns. Each column must be non-null, but the individual values may repeat.
  >
  > Reference   ·   https://www.postgresql.org/docs/18/ddl-constraints.html#DDL-CONSTRAINTS-PRIMARY-KEYS
  - Purpose   ·   Identify each row uniquely.
  - Rule   ·   All key columns are non-null. The full key is unique.
  - Design   ·   Choose one stable column or a combination.
  - SQL:

    ```sql
    CREATE TABLE artist (
        id   integer PRIMARY KEY,
        name text NOT NULL
    );
    INSERT INTO artist VALUES
        (1, 'Led Zeppelin'),
        (2, 'AC/DC');

    -- rejected: id 2 already exists
    INSERT INTO artist VALUES (2, 'Queen');
    ```

  - Diagram   ·   One id, one row *(with diagram)*
- Logical key
  > The slides use “logical key” for a business lookup field. A candidate key is a minimal set of attributes that uniquely identifies a row. A suitable business key can serve as the primary key. If it changes often, a separate surrogate key can keep references stable.
  - Purpose   ·   Find records using business information.
  - Rule   ·   A lookup field alone does not guarantee uniqueness.
  - Design   ·   Use a stable candidate key if it must identify a row.
  - SQL:

    ```sql
    -- look up a row by business data
    SELECT id, name
    FROM artist
    WHERE name = 'AC/DC';

    -- keep the lookup value unique
    ALTER TABLE artist
        ADD CONSTRAINT artist_name_key UNIQUE (name);
    ```

  - Diagram   ·   Look up by name *(with diagram)*
- Foreign key
  > A foreign key may use several columns. The target can be a primary key, a non-deferrable unique constraint, or the columns of a suitable non-partial unique index. A table can also reference itself. With the default MATCH SIMPLE, a null in any referencing column exempts that row from the match requirement.
  >
  > Reference   ·   https://www.postgresql.org/docs/18/ddl-constraints.html#DDL-CONSTRAINTS-FK
  - Purpose   ·   Keep references between rows valid.
  - Rule   ·   A non-null single-column value must match a parent key.
  - Design   ·   Use NOT NULL when the relationship is mandatory.
  - SQL:

    ```sql
    CREATE TABLE album (
        id        integer PRIMARY KEY,
        title     text NOT NULL,
        artist_id integer NOT NULL REFERENCES artist(id)
    );
    INSERT INTO album VALUES
        (1, 'Who Made Who', 2),
        (2, 'IV', 1);

    -- rejected: there is no artist 9
    INSERT INTO album VALUES (3, 'Greatest Hits', 9);
    ```

  - Diagram   ·   album references artist *(with diagram)*
- Surrogate key
  > The slides favor generated integers. PostgreSQL also supports other key types. Integer comparisons can be cheaper than long text comparisons, but actual join performance depends on data, indexes and the query plan. A surrogate key does not prevent duplicate business records. Add a suitable uniqueness constraint when needed.
  >
  > Reference   ·   https://www.postgresql.org/docs/18/ddl-identity-columns.html
  - Purpose   ·   Separate row identity from business data.
  - Rule   ·   IDENTITY generates values. Uniqueness needs a constraint.
  - Design   ·   Integer IDs are compact and easy to reference.
  - SQL:

    ```sql
    CREATE TABLE genre (
        id   integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
        name text NOT NULL
    );

    -- no id in the INSERT: PostgreSQL generates it
    INSERT INTO genre (name)
    VALUES ('Rock'), ('Metal')
    RETURNING id, name;
    ```

  - Diagram   ·   Generated ids *(with diagram)*
- Key points
  > A recap of this sheet in plain statements.
  - Composite key   ·   Parts may repeat. Only the complete combination is unique.
  - Composite key   ·   Every component must be non-null.
  - Identity column   ·   No uniqueness guarantee. Add PRIMARY KEY or UNIQUE.
  - Business key   ·   Can be the primary key if unique and non-null. Prefer a stable key.

## 02  Design & joins

**02   Design / & joins**

> Study the branches from top to bottom. Each idea shows its statements first, then a code example, then a diagram of the tables. Key points repeats the main facts as plain statements.
>
> Source slides · 15 Dec 2026  
> 15.50.37   Database Normalization (3NF)  
> 15.52.22   Integer Reference Pattern  
> 16.26.17   The JOIN Operation
>
> Follow the design sequence from dependencies to storage, then to retrieval. The code continues from sheet 01, where artist, album and genre were created. Sheet 04 applies the same sequence to a query.

- Third normal form / 3NF
  > X → A means that equal values of X imply equal values of A. The dependency is nontrivial when A is outside X. A superkey uniquely identifies a row. A candidate key is a minimal superkey. A prime attribute belongs to at least one candidate key.
  >
  > The slides recommend integer references as a practical technique. Key type alone does not determine normal form.
  >
  > Reference   ·   https://www.cs.rpi.edu/~sibel/csci4380/fall2026/lecture_notes/lecture5.html
  - Purpose   ·   Reduce repeated facts and inconsistent updates.
  - Rule   ·   For each nontrivial X → A, X is a superkey or A is prime.
  - Design   ·   Store each fact with the key that determines it.
  - SQL:

    ```sql
    -- not 3NF: the genre name would repeat in every row
    --   track_flat(id, title, genre_name)

    -- 3NF: the name is stored once, in genre
    CREATE TABLE track (
        id       integer PRIMARY KEY,
        title    text NOT NULL,
        genre_id integer REFERENCES genre(id)
    );
    ```

  - Diagram   ·   Before and after 3NF *(with diagram)*
- One-to-many
  > The same foreign key value may appear in several child rows. A UNIQUE constraint on that foreign key would instead limit the number of matching children. A parent can have no children.
  >
  > Reference   ·   https://www.postgresql.org/docs/18/ddl-constraints.html#DDL-CONSTRAINTS-FK
  - Purpose   ·   Connect one parent to many child rows.
  - Rule   ·   Each child reference points to at most one parent.
  - Design   ·   Place the foreign key on the many side.
  - SQL:

    ```sql
    -- several tracks can store the same genre_id
    INSERT INTO track VALUES
        (1, 'Black Dog', 1),
        (2, 'Stairway', 1),
        (3, 'About to Rock', 2),
        (4, 'Who Made Who', 2);

    -- all children of one parent: Black Dog, Stairway
    SELECT title FROM track WHERE genre_id = 1;
    ```

  - Diagram   ·   One genre, many tracks *(with diagram)*
- Integer references
  > A foreign key constraint checks the stored value. Repeating the same ID in different children is expected. Repeating descriptive facts across those rows creates avoidable update work.
  - Purpose   ·   Refer to a parent without copying its description.
  - Rule   ·   Use compatible types for both sides of the reference.
  - Design   ·   Store the parent ID in the child. Generate it only once.
  - SQL:

    ```sql
    -- the album row stores only the integer 2
    SELECT title, artist_id FROM album WHERE id = 1;

    -- the name is read from the parent row: AC/DC
    SELECT name FROM artist WHERE id = 2;
    ```

  - Diagram   ·   The child stores the parent ID *(with diagram)*
- JOIN … ON
  > JOIN defaults to INNER JOIN. An explicit ON expression states the matching condition. A foreign key enforces integrity independently of the query. A join can run without a declared foreign key. USING is another option for matching identically named columns.
  >
  > Reference   ·   https://www.postgresql.org/docs/18/queries-table-expressions.html#QUERIES-JOIN
  - Purpose   ·   Combine rows during a SELECT query.
  - Rule   ·   An inner join returns each pair for which ON is true.
  - Design   ·   Match the child reference to the parent key.
  - SQL:

    ```sql
    SELECT a.title, r.name
    FROM album AS a
    JOIN artist AS r ON a.artist_id = r.id
    ORDER BY a.id;
    ```

  - Diagram   ·   Follow the matching IDs *(with diagram)*
- Key points
  > A recap of this sheet in plain statements.
  - One-to-many   ·   The many side stores the foreign key.
  - One-to-many   ·   Several children can reference one parent.
  - JOIN   ·   Works without a foreign key. ON defines which pairs match.
  - Foreign key   ·   Independently enforces valid references.
  - 3NF   ·   An integer ID does not guarantee it. Check functional dependencies.

## 03  Delete rules

**03   Delete rules / ON DELETE**

> Study the branches from top to bottom. Each action shows its statements first, then a code example, then a before and after diagram. Key points repeats the main facts as plain statements.
>
> Source slides · 15 Dec 2026  
> 16.33.04   ON DELETE CASCADE  
> 16.33.32   ON DELETE Choices
>
> ON DELETE belongs to a foreign key. It determines what happens to referencing rows when a referenced row is deleted. Deleting a child does not delete its parent through that foreign key.
>
> Every code block is a complete example on a fresh track table, and each one starts from the same rows: genre holds Rock (1) and Metal (2). Sheet 05 has a script that restores the rows between trials.
>
> PostgreSQL clarification · NO ACTION is the default. RESTRICT has different timing. SET DEFAULT is included for completeness. See sheet 05 for a controlled comparison.

- NO ACTION   ·   default
  > PostgreSQL normally checks at the end of the statement. A DEFERRABLE foreign key with checking deferred allows time to repair the reference before the check takes place. NO ACTION does not permit persistent orphan references.
  >
  > Reference   ·   https://www.postgresql.org/docs/18/ddl-constraints.html#DDL-CONSTRAINTS-FK
  - Effect   ·   Reject any broken reference at check time.
  - Condition   ·   Deferral requires a deferrable, deferred constraint.
  - SQL:

    ```sql
    -- no ON DELETE clause: NO ACTION is the default
    CREATE TABLE track (
        id       integer PRIMARY KEY,
        title    text NOT NULL,
        genre_id integer REFERENCES genre(id)
    );
    INSERT INTO track VALUES
        (1, 'Black Dog', 1), (2, 'Stairway', 1),
        (3, 'About to Rock', 2), (4, 'Who Made Who', 2);

    DELETE FROM genre WHERE name = 'Metal';
    -- ERROR: Metal is still referenced by tracks 3 and 4
    ```

  - Diagram   ·   Before and after NO ACTION *(with diagram)*
- RESTRICT
  - Effect   ·   Block deletion while child rows reference the parent.
  - Condition   ·   This deletion check cannot be deferred.
  - SQL:

    ```sql
    CREATE TABLE track (
        id       integer PRIMARY KEY,
        title    text NOT NULL,
        genre_id integer REFERENCES genre(id)
                 ON DELETE RESTRICT
    );
    INSERT INTO track VALUES
        (1, 'Black Dog', 1), (2, 'Stairway', 1),
        (3, 'About to Rock', 2), (4, 'Who Made Who', 2);

    DELETE FROM genre WHERE name = 'Metal';
    -- ERROR: Metal is still referenced by tracks 3 and 4
    ```

  - Diagram   ·   Before and after RESTRICT *(with diagram)*
- CASCADE
  > ON DELETE CASCADE removes entire referencing rows. ON UPDATE CASCADE propagates a changed parent key into the matching foreign key columns.
  - Effect   ·   Delete every child row referencing the deleted parent.
  - Condition   ·   Use when the child should disappear with its parent.
  - SQL:

    ```sql
    CREATE TABLE track (
        id       integer PRIMARY KEY,
        title    text NOT NULL,
        genre_id integer REFERENCES genre(id)
                 ON DELETE CASCADE
    );
    INSERT INTO track VALUES
        (1, 'Black Dog', 1), (2, 'Stairway', 1),
        (3, 'About to Rock', 2), (4, 'Who Made Who', 2);

    DELETE FROM genre WHERE name = 'Metal';
    -- Metal is deleted, and tracks 3 and 4 with it
    ```

  - Diagram   ·   Before and after CASCADE *(with diagram)*
- SET NULL
  - Effect   ·   Keep child rows and clear the reference.
  - Condition   ·   The affected columns must allow NULL.
  - SQL:

    ```sql
    CREATE TABLE track (
        id       integer PRIMARY KEY,
        title    text NOT NULL,
        genre_id integer REFERENCES genre(id)
                 ON DELETE SET NULL
    );
    INSERT INTO track VALUES
        (1, 'Black Dog', 1), (2, 'Stairway', 1),
        (3, 'About to Rock', 2), (4, 'Who Made Who', 2);

    DELETE FROM genre WHERE name = 'Metal';
    -- tracks 3 and 4 stay, with genre_id NULL

    -- find the tracks that lost their genre
    SELECT title FROM track WHERE genre_id IS NULL;
    ```

  - Diagram   ·   Before and after SET NULL *(with diagram)*
- SET DEFAULT
  > This additional PostgreSQL option can fail if the default is non-null and has no matching parent.
  - Effect   ·   Keep child rows and apply the column defaults.
  - Condition   ·   The resulting values must still satisfy all constraints.
  - SQL:

    ```sql
    CREATE TABLE track (
        id       integer PRIMARY KEY,
        title    text NOT NULL,
        genre_id integer DEFAULT 1 REFERENCES genre(id)
                 ON DELETE SET DEFAULT
    );
    INSERT INTO track VALUES
        (1, 'Black Dog', 1), (2, 'Stairway', 1),
        (3, 'About to Rock', 2), (4, 'Who Made Who', 2);

    DELETE FROM genre WHERE name = 'Metal';
    -- tracks 3 and 4 stay, with genre_id 1 (Rock)
    ```

  - Diagram   ·   Before and after SET DEFAULT *(with diagram)*
- Key points
  > A recap of this sheet in plain statements.
  - NO ACTION   ·   Its check can wait if the constraint is deferrable and deferred.
  - RESTRICT   ·   Cannot defer the deletion check.
  - SET NULL   ·   The child survives. Its optional reference is cleared.
  - SET DEFAULT   ·   The child survives. It needs a valid replacement value.
  - CASCADE   ·   Removes the entire child row. The direction is parent to child.

## 04  Example · JOIN

**04   Example / Albums & artists**

> This example finds the artist who recorded each album. Read steps 1–4 in order. The code under steps 1–3 runs in an empty database. The step 3 note contains the same example as one script on temporary tables. Each diagram sits under the step it belongs to.
>
> Source slides · Integer Reference Pattern and The JOIN Operation  
> 15.52.22 and 16.26.17 · 15 Dec 2026

- 1   Model the tables
  > PK means primary key. FK means foreign key. An album title supports lookup but may repeat. Store the artist name once in artist. A name change then affects only one artist row. Storing the name in album would introduce the dependency album.id → artist_id → artist name.
  - artist   ·   id (PK), name
  - album   ·   id (PK), title, artist_id (FK)
  - Reference   ·   album.artist_id → artist.id
  - SQL:

    ```sql
    CREATE TABLE artist (
        id   integer PRIMARY KEY,
        name text NOT NULL
    );
    CREATE TABLE album (
        id        integer PRIMARY KEY,
        title     text NOT NULL,
        artist_id integer NOT NULL REFERENCES artist(id)
    );
    ```

  - Diagram   ·   The two tables *(with diagram)*
- 2   Trace the IDs
  - Album 1   ·   Who Made Who has artist_id 2.
  - Album 2   ·   IV has artist_id 1.
  - Artists   ·   1 is Led Zeppelin and 2 is AC/DC.
  - SQL:

    ```sql
    INSERT INTO artist VALUES
        (1, 'Led Zeppelin'),
        (2, 'AC/DC');
    INSERT INTO album VALUES
        (1, 'Who Made Who', 2),
        (2, 'IV', 1);
    ```

- 3   Write the JOIN
  > Section 04 of PostgreSQL-Practice.sql. Run this entire block in a fresh session.

  ```sql
  -- 04  JOIN  |  Match each album to its artist.
  -- Use a fresh session with no open transaction. Run through ROLLBACK.
  BEGIN;
  SET LOCAL search_path = pg_temp, pg_catalog;
  CREATE TEMP TABLE artist (
      id integer PRIMARY KEY,
      name text NOT NULL
  );
  CREATE TEMP TABLE album (
      id integer PRIMARY KEY,
      title text NOT NULL,
      artist_id integer NOT NULL REFERENCES artist(id)
  );
  INSERT INTO artist VALUES (1, 'Led Zeppelin'), (2, 'AC/DC');
  INSERT INTO album VALUES (1, 'Who Made Who', 2), (2, 'IV', 1);

  -- 04A  Goal: return the album title and artist name in album ID order.

  -- 04B  JOIN on the foreign key
  SELECT a.title, r.name
  FROM album AS a
  JOIN artist AS r ON a.artist_id = r.id
  ORDER BY a.id;

  -- 04C  Both joins find two rows. Only a.artist_id = r.id follows the declared relationship.
  SELECT a.title, correct.name AS via_artist_id, wrong.name AS via_album_id
  FROM album AS a
  JOIN artist AS correct ON a.artist_id = correct.id
  JOIN artist AS wrong ON a.id = wrong.id
  ORDER BY a.id;
  ROLLBACK;
  ```

  - SQL:

    ```sql
    SELECT a.title, r.name
    FROM album AS a
    JOIN artist AS r ON a.artist_id = r.id
    ORDER BY a.id;
    ```

  - a refers to album and r refers to artist.
  - ON matches album.artist_id to artist.id.
- 4   Read the result
  - Who Made Who   →   AC/DC
  - IV   →   Led Zeppelin
  - Joining a.id to r.id would swap the two artists.
  - Both joins return two rows. Check the pairs, not just the count.
  - Diagram   ·   Correct and wrong pairs *(with diagram)*

## 05  Example · DELETE

**05   Example / Tracks & genres**

> This example shows which tracks survive when Metal is deleted. Read steps 1–4 in order. The code under steps 1–2 runs in an empty database. The step 2 note contains both SQL trials as one script on temporary tables. Each diagram sits under the step it belongs to.
>
> Source slides · ON DELETE CASCADE and ON DELETE Choices  
> 16.33.04 and 16.33.32 · 15 Dec 2026  
> The slides use two column labels for genre names. This lab uses genre.name throughout.

- 1   Inspect the rows
  - Parent   ·   genre.id is referenced by track.genre_id.
  - Rock (1)   ·   Black Dog and Stairway
  - Metal (2)   ·   About to Rock and Who Made Who
  - SQL:

    ```sql
    CREATE TABLE genre (
        id   integer PRIMARY KEY,
        name text NOT NULL
    );
    CREATE TABLE track (
        id       integer PRIMARY KEY,
        title    text NOT NULL,
        genre_id integer REFERENCES genre(id)
                 ON DELETE CASCADE
    );
    INSERT INTO genre VALUES (1, 'Rock'), (2, 'Metal');
    INSERT INTO track VALUES
        (1, 'Black Dog', 1), (2, 'Stairway', 1),
        (3, 'About to Rock', 2), (4, 'Who Made Who', 2);
    ```

  - Diagram   ·   The starting rows *(with diagram)*
- 2   Run both policies
  > Section 05 of PostgreSQL-Practice.sql. Run this entire block in a fresh session. A savepoint restores the original data before the second trial.

  ```sql
  -- 05  DELETE  |  Compare how many tracks remain under each policy.
  -- Run this whole block in a fresh session. Only temporary rows are changed.
  BEGIN;
  SET LOCAL search_path = pg_temp, pg_catalog;
  CREATE TEMP TABLE genre (
      id integer PRIMARY KEY,
      name text NOT NULL
  );
  CREATE TEMP TABLE track (
      id integer PRIMARY KEY,
      title text NOT NULL,
      genre_id integer,
      CONSTRAINT track_genre_fk FOREIGN KEY (genre_id)
          REFERENCES genre(id) ON DELETE CASCADE
  );
  INSERT INTO genre VALUES (1, 'Rock'), (2, 'Metal');
  INSERT INTO track VALUES
      (1, 'Black Dog', 1), (2, 'Stairway', 1),
      (3, 'About to Rock', 2), (4, 'Who Made Who', 2);

  -- 05A  Delete Metal, then inspect the child rows.
  SAVEPOINT original_rows;
  DELETE FROM pg_temp.genre WHERE name = 'Metal';
  SELECT 'CASCADE' AS policy, id, title, genre_id
  FROM track ORDER BY id;

  -- 05B  Restore the same rows and change only the foreign key action.
  ROLLBACK TO SAVEPOINT original_rows;
  ALTER TABLE pg_temp.track DROP CONSTRAINT track_genre_fk;
  ALTER TABLE pg_temp.track ADD CONSTRAINT track_genre_fk
      FOREIGN KEY (genre_id) REFERENCES genre(id) ON DELETE SET NULL;
  DELETE FROM pg_temp.genre WHERE name = 'Metal';
  SELECT 'SET NULL' AS policy, id, title, genre_id
  FROM track ORDER BY id;

  -- 05C  count(*) counts every row. count(genre_id) skips NULLs.
  SELECT count(*) AS tracks, count(genre_id) AS tracks_with_genre
  FROM track;
  ROLLBACK;
  ```

  - SQL:

    ```sql
    genre_id integer REFERENCES genre(id)
        ON DELETE CASCADE
    ```

  - `DELETE FROM genre WHERE name = 'Metal';`
  - Restore the rows, then retry with ON DELETE SET NULL.
- 3   CASCADE result
  - Before   ·   Four tracks reference two genres.
  - After   ·   Only Black Dog and Stairway remain.
  - Both tracks with genre_id = 2 were deleted.
  - Diagram   ·   Before and after CASCADE *(with diagram)*
- 4   Compare policies
  > For the SET DEFAULT variant, change the column definition to genre_id integer DEFAULT 1 REFERENCES genre(id) ON DELETE SET DEFAULT. The Rock row must exist. The NO ACTION comparison uses the normal immediate check. If execution stops after an expected constraint error, run ROLLBACK before the next trial.
  - NO ACTION or RESTRICT   ·   Both block this deletion.
  - SET NULL   ·   All four tracks remain. Two lose their genre.
  - SET DEFAULT   ·   With default 1, both move to Rock.
  - After SET NULL, COUNT(\*) is 4 and COUNT(genre_id) is 2.
  - The Rock tracks stay the same in every column.
  - Diagram   ·   Delete outcomes *(with diagram)*
