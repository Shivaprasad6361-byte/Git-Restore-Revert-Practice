\# Git Restore, Revert and Reset Practice



\## 1. Initialize repository

\- Ran git init -b main.

\- Created calc.py with add(a, b).

\- Committed the initial version.



\## 2. Discard unstaged changes

\- Added multiply(a, b) to calc.py.

\- Did not stage the change.

\- Ran git restore calc.py.

\- Verified multiply() was removed and working tree was clean.



\## 3. Unstage changes

\- Added multiply(a, b) again.

\- Ran git add calc.py.

\- Ran git restore --staged calc.py.

\- Verified the modification remained unstaged.



\## 4. Add utility

\- Committed the multiply function.

\- Created utils.py with square(x).

\- Committed utils.py.



\## 5. Revert a bug

\- Changed add(a, b) to return a - b.

\- Committed the buggy implementation.

\- Ran git revert on the bug commit.

\- Verified add(a, b) returned to a + b.



\## 6. Reset history

\- Ran git reset --hard eaab2a4.

\- Verified HEAD pointed to the Add multiply function commit.

\- Verified utils.py was removed from the working tree.



\## 7. Configure remote

\- Ran git remote add origin with the GitHub repository URL.

\- Ran git remote -v and verified the fetch and push URLs.



\## 8. Push

\- Ran git push -u origin main.

\- GitHub confirmed that main was pushed successfully.



\## 9. Final verification

\- Used git log to inspect commit history.

\- Used git status to inspect working tree.

\- Inspected calc.py to verify its contents.

