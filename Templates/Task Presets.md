# Presets for tasks

preset file_tasks
```
not done
(path includes {{query.file.path}}) OR (tags include {{query.file.filenameWithoutExtension}})
show tree
sort by priority
```

preset file_tasks_archived
```
done
(path includes {{query.file.path}}) OR (tags include {{query.file.filenameWithoutExtension}})
show tree
sort by done reverse
```
