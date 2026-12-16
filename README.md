# career-program-skills

Claude skills for career switchers moving into data science.

## target-companies-data-science

Goes from your transferable skills to a map of where you could work as a data scientist.

**What it does**
0. Finds your course syllabus (saved notes, then asks you, then the course website).
1. Gathers your background from your CV, profiles (LinkedIn, ResearchGate, GitHub) or a short interview.
2. Lists your transferable skills for you to validate.
3. Maps them to domains and industries for you to confirm.
4. Searches for companies in Germany using curated startup maps and employer lists, plus extra web sources.
5. Builds a table: company, domain(s), what they do, potential data science roles, website.
6. Lists the technical skills those roles need, and whether you'll get them from the course, the capstone or self-study.
7. Suggests capstone project ideas that show those skills to your target companies.

**How to use it**
1. Download `SKILL.md` into a folder named `target-companies-data-science`.
2. Add it to Claude (claude.ai: Settings > Capabilities > Skills, or Claude Code: `~/.claude/skills/`).
3. Ask Claude: *"Help me find target companies for my data science career."*

**Notes**
- Company sources come from the neuefische Career Program curated resource list and focus on Germany.
- Some sites block automated access. The skill falls back to a browser or asks you to paste names.
- Roles are marked **[real]** (seen in an open posting) or **[inferred]**.

## License
MIT
