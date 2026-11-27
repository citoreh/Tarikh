# تاریخ شفاهی — Tarikh Shafahi

A static timeline and wiki built from Iranian oral-history interviews.

**Site:** https://citoreh.github.io/Tarikh/

- **خط زمانی (Timeline):** dated events as each narrator tells them, filterable by narrator, category and text.
- **دانشنامه (Wiki):** people, narrators, places, organisations and events/topics, showing who talks about each one, its place on the timeline, related entries, and (for some entries) an article written from the interviews with citations.

## How it's made

The data is generated locally by the oral-history dashboard (`oral-history-dashboard/publish.sh`) and committed here as JSON in `data/`. The page (`index.html`) only reads those files; it makes no AI or server requests.

Timeline events, summaries and wiki articles were extracted and written by an AI model (Claude) from the transcripts. They are personal recollections, not verified facts, and may contain extraction errors.

## Sources and rights

The transcripts come from [iranhistory.net](https://iranhistory.net) (Iranian Oral History Project, Harvard University); all rights belong to their owners. This site quotes only short excerpts and links to the original interview pages for the full text.
