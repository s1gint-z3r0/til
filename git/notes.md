# git notes: attach metadata without touching the commit
    git notes add -m "reviewed" <sha>
    git log --show-notes
They live in refs/notes/commits and are NOT pushed by default:
    git push origin refs/notes/commits
