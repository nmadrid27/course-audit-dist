# Course Audit (Claude Desktop plugin)

Evidence-backed Blackboard curriculum audit toolkit for SCAD Foundation Studies associate chairs, packaged as a Claude Desktop plugin.

## Install (Claude Desktop)

1. Download the latest **claude-course-audit.plugin** from [Releases](https://github.com/nmadrid27/course-audit-dist/releases/latest).
2. In Claude Desktop, open **Customize**, then **Plugins**, then **Upload plugin**, and choose the downloaded file.
3. Start a new conversation so the skills load. Begin with: `Start a course audit.`

## Requirements

- Claude Desktop, with its official browser integration enabled for authenticated Blackboard review.
- Permission to review the relevant Blackboard courses and Grade Center.
- For generating the Word audit reports: Python 3.11 or newer with `python-docx` installed (`pip install python-docx`, or a virtual environment on an externally-managed Python).

## Notes

- A managed work laptop may block plugin upload or the browser integration. Confirm device policy first.
- The plugin guides an evidence-backed review through your own authenticated browser session. It contains no Blackboard credentials and stores no student data.
