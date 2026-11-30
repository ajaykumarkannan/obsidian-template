---
date: {{date:YYYY-MM-DD}}
tags:
- weekly
---
# Weekly Planning - Week of {{date:YYYY-MM-DD}}
* [ ] Weekly planning doc 📅 {{date:YYYY-MM-DD}} 🔺

## This Week's Focus
*What are the 2-3 most important outcomes for this week?*

### Leadership Priorities
*What are the priorities for the leadership team? Have they changed from last week?*

### Team Development
*Which team members development plan are you going to review this week?*

### Strategic Initiatives
*What strategic initiatives for the team need attention from you? Where is the planning doc?*

## Reflection Questions
*End of week review*
- What went well this week?
- What could be improved?
- What should I delegate or stop doing?
- Key insights for next week?

## Next Week Preview
*Brief look ahead*
- Upcoming deadlines:
- Key decisions needed:
- Preparation required:


## Daily Notes
```dataviewjs
let currentWeek = dv.current().date?.weekNumber;

if (currentWeek) {
    let dailies = dv.pages("#daily")
        .where(n => n.date && n.date.weekNumber == currentWeek)
        .sort(n => n.date);

    if (dailies.length > 0) {
        for (let daily of dailies) {
            dv.header(3, daily.file.link);
            let content = await dv.io.load(daily.file.path);
            // - Remove YAML/Properties (--- ... ---)
            // - Remove Task code blocks (```tasks ... ```)
            let cleanContent = content
                .replace(/^---[\s\S]*?---\n/, "") // Removes Properties
                .replace(/```tasks[\s\S]*?```/g, "") // Removes Task blocks
                .replace(/#+ To-dos[\s\S]*?(?=\n#+ |$)/g, "") // Remove To-dos section
                .replace(/#+ Linked To-dos[\s\S]*?(?=\n#+ |$)/g, "") // Remove Linked To-dos section
                .replace(/#+ Meetings[\s\S]*?(?=\n#+ |$)/g, "") // Remove Meetings
                .replace(/#+ Archived[\s\S]*?(?=\n#+ |$)/g, "") // Remove achived section
                .replace(/#+ [^\n]+\s*(?=\n#+ |$)/g, ""); // Matches a header, any whitespace, then either another header or end of file
            dv.paragraph(cleanContent);
        }
    } else {
        dv.paragraph("*No daily notes found for this week.*");
    }

} else {
    dv.header(2, "⚠️ Missing Date");
    dv.paragraph("This file needs a `date` property (e.g., `date: 2024-05-20`) in the YAML frontmatter to filter by week.");
}
```

## 1-on-1 Notes

```dataviewjs
let currentWeek = dv.current().date?.weekNumber;
let currentYear = dv.current().date?.year;

if (currentWeek && currentYear) {
    let pages = dv.pages("#oneonones");
    let foundAny = false;

    for (let page of pages) {
        let content = await dv.io.load(page.file.path);
        // Split the file into sections based on '## ' headers
        let sections = content.split(/\n(?=## )/);

        // Find sections that match dates in the current week
        let matchingSections = [];
        for (let s of sections) {
            let dateMatch = s.match(/^## (\d{4}-\d{2}-\d{2})/);
            if (dateMatch) {
                let sectionDate = dv.date(dateMatch[1]);
                if (sectionDate && sectionDate.weekNumber === currentWeek && sectionDate.year === currentYear) {
                    matchingSections.push({section: s, date: dateMatch[1]});
                }
            }
        }

        if (matchingSections.length > 0) {
            foundAny = true;
            let fileName = page.file.name;

            for (let {section, date} of matchingSections) {
                // Create a link to the specific date section using wikilink syntax
                dv.paragraph(`### [[${fileName}#${date}]]`);
                // Remove the first line (the ## Date heading)
                let cleanSection = section.replace(/^## .*\n?/, "");
                dv.paragraph(cleanSection.trim());
            }
            dv.paragraph("---");
        }
    }

    if (!foundAny) {
        dv.paragraph("*No 1-on-1 notes found for this week.*");
    }
} else {
    dv.header(2, "⚠️ Missing Date");
    dv.paragraph("This file needs a `date` property (e.g., `date: 2024-05-20`) in the YAML frontmatter to filter by week.");
}
```

## Meetings
```dataviewjs
let currentWeek = dv.current().date?.weekNumber;

if (currentWeek) {
    let meetings = dv.pages("#meetings")
        .where(n => n.date && n.date.weekNumber == currentWeek)
        .sort(n => n.date);

    if (meetings.length > 0) {
        for (let meeting of meetings) {
            dv.header(3, meeting.file.link);
            let content = await dv.io.load(meeting.file.path);
            // Optional: Strip out YAML/Properties for cleaner reading
            dv.paragraph(content.replace(/^---[\s\S]*?---\n/, ""));
        }
    } else {
        dv.paragraph("*No meetings recorded this week.*");
    }

    dv.paragraph("---");

} else {
    dv.header(2, "⚠️ Missing Date");
    dv.paragraph("This file needs a `date` property (e.g., `date: 2024-05-20`) in the YAML frontmatter to filter by week.");
}
```

## Archived
```dataviewjs
let weekStart = dv.current().date;
let weekEnd = weekStart ? weekStart.plus({days: 7}) : null;

if (weekStart && weekEnd) {
    let tasks = dv.pages()
        .where(p => p.file.path !== dv.current().file.path)
        .file.tasks
        .where(t => t.completed && t.completion >= weekStart && t.completion < weekEnd);

    if (tasks.length > 0) {
        let taskList = [];
        for (let task of tasks) {
            let fileName = task.path.split('/').pop().replace('.md', '');
            // Remove any markdown headings from the task text
            let cleanText = task.text.replace(/^#+\s+/, '');
            // Link to the specific task using block reference
            taskList.push(`- [x] ${cleanText} ([[${task.path}#^${task.line}|${fileName}]])`);
        }
        dv.paragraph(taskList.join('\n'));
    } else {
        dv.paragraph("*No completed tasks found for this week.*");
    }
} else {
    dv.header(2, "⚠️ Missing Date");
    dv.paragraph("This file needs a `date` property (e.g., `date: 2024-05-20`) in the YAML frontmatter.");
}
```
