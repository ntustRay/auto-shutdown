# AGENTS.md

- This is a Windows desktop app built with Python and Tkinter. `main.py` starts the app, `src/ui/` owns the interface, and `src/scheduler.py` integrates with Windows Task Scheduler.
- Keep time format changes separate from the stored schedule and preserve compatibility with existing local settings.
- Run `python tests/run_all_tests.py` from the repository root. Start with the mocked scheduler tests for scheduling changes and use a disposable Windows test environment for checks that create a real scheduled task or shut the machine down.
- See [README.md](README.md) for supported Windows behavior and [tests/README.md](tests/README.md) for the test suite.
