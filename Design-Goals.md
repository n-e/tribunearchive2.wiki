## Misc.

- Rewrite in a modern stack (i.e. not Perl/Catalyst)

## Ingestion

- More resilient ingestion : don't lose messages if message ids conflict, are not ascending or other unexpected conditions happen
- Log the errors in a more accessible format
- Store the raw messages or the whole response body

## Message display

- Convert malformed messages to proper html
- Display messages containing a hrefs properly

## Search

- Search URLs (both URL contents and target)
- Search neighbouring posts / conversations