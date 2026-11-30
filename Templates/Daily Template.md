---
tags:
- daily
date: {{date}}
---

## Linked To-dos
```tasks
(due on or before {{date}}) OR (path includes {{query.file.path}})
not done
show tree
sort by priority
```

## Today's Top 3

## To-dos

## Meetings
```dataviewjs
let targetDate = dv.current().date?.toString().substring(0, 10);

if (targetDate) {
    let pages = dv.pages("#oneonones");

    for (let page of pages) {
        let content = await dv.io.load(page.file.path);

        // 1. Split the file into sections based on '## ' headers
        // This creates an array of every section in the note
        let sections = content.split(/\n(?=## )/);

        // 2. Look for the section that starts with our target date
        let match = sections.find(s => s.startsWith(`## ${targetDate}`));

        if (match) {
            // Create a link to the specific date section using wikilink syntax
            let fileName = page.file.name;
            dv.header(3, `[[${fileName}#${targetDate}]]`);
            // Remove the first line (the ## Date heading) and any subsequent heading with the date
            let cleanSection = match
                .replace(/^## .*\n?/, "")  // Remove the ## Date heading
                .replace(/^#+\s*\d{4}-\d{2}-\d{2}\s*\n?/m, "");  // Remove any heading that's just the date
            dv.paragraph(cleanSection.trim());
            dv.paragraph("---");
        }
    }
}
```
```dataviewjs
// 1. Get the date from the current note as a string
let targetDate = dv.current().date?.toString();

if (targetDate) {
    // 2. Find all #meetings where the date matches exactly
    let meetings = dv.pages("#meetings")
        .where(m => m.date && m.date.toString() == targetDate);

    if (meetings.length > 0) {
        for (let meeting of meetings) {
            dv.header(3, meeting.file.link);

            // 3. Load and display the content
            let content = await dv.io.load(meeting.file.path);

            // This line removes the YAML metadata block so it looks clean
            dv.paragraph(content.replace(/^---[\s\S]*?---\n/, ""));
        }
    }
} else {
    dv.paragraph("⚠️ **Error**: This note needs a `date` property (e.g., date: 2024-05-20).");
}
```

## Archived
```tasks
done on {{date}}
path does not include {{query.file.path}}
show tree
```
