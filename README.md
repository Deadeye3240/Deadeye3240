# Hi — I'm Dylan (aka Deadeye3240) 👋

Linux user, security enthusiast, and builder of practical tools for working with large datasets and ethical testing. I create small, focused utilities that solve real problems: safe tooling for huge files, simple Nmap helpers, and other automation scripts I use every day.

## Quick bio
- 🔧 Focus: Python, Bash, Lua, Linux  
- 🔍 Interests: large-file processing, data tooling, ethical security testing, automation  
- 🎮 Also into gaming and tinkering with new tech  

## Projects
- **Deadeye3240** — Personal utilities and small tools I keep handy. (This repo contains general scripts, configs, and experimental utilities I use on the daily.)
- **http-info-collectors** — A collection of lightweight Nmap scripts I use a lot. Simple, practical scripts for grabbing HTTP info during assessments. If you can improve or add more useful Nmap scripts, PRs are welcome.
- **bigfileinspector** — A memory-safe tool to browse and search extremely large text files (10+ GB). Streams files line-by-line so you can search, page, and export matches without crashing your machine. Great for handling large delimited dumps or logs; includes interactive paging, regex and field searches, and export options.

## Quick usage (bigfileinspector)
- Browse a large file interactively:
  `python3 bigfile_inspector.py /path/to/largefile.txt -i`
- Find first 50 matches of `testuser`:
  `python3 bigfile_inspector.py /path/to/largefile.txt -s testuser -l 50`
- Search 2nd field (colon-delimited) for `@example.com` and export:
  `python3 bigfile_inspector.py /path/to/largefile.txt -f 1 --field-substring "@example.com" -e results.txt`
- Regex for MD5-like fields:
  `python3 bigfile_inspector.py /path/to/largefile.txt -r "\b[a-f0-9]{32}\b"`

## Tech & tools
Python · Bash · Lua · Git · Linux · Nmap

## Contact
- GitHub: https://github.com/deadeye3240 
- Email: deadeye3240@gmail.com

## Notes
- All tools are meant for **ethical use only** — run only on systems/data you own or have explicit permission to test. If you want to collaborate or suggest improvements, open an issue or send a PR.

Thanks for stopping by — feel free to browse the repos or ping me if you want to collaborate.
