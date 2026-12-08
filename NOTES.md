# Notes

**What broke:**
Freshers were getting filtered out because `min_years` grabbed the last number in ranges like `"0-2 yrs"` instead of the first. On top of that, `normalize_city` didn't lowercase inputs before checking aliases (so `"Bangalore"` slipped through), and `dedupe` was case-sensitive.

**What I changed:**
Fixed `normalize_city` to lowercase before looking up aliases, switched `min_years` to pick the first number, and updated `dedupe` to compare lowercased company/title with normalized cities. Also added a single-file mobile-first `index.html` with a city dropdown and search bar.

**What I threw away:**
Nothing—kept the Python functions and signatures as-is and skipped any heavy frontend tooling since plain HTML/CSS/JS did the job cleanly.
