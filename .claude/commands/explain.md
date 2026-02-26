# Skill: /explain
#
# HOW IT WORKS:
#   When you type "/explain volcanoes", Claude Code sends the text below
#   to Claude, replacing $ARGUMENTS with the word "volcanoes".
#
# COST OPTIMIZATION:
#   - The prompt is intentionally SHORT (fewer words = fewer tokens = less cost)
#   - We limit the response to 3 bullet points (short output = less cost)
#   - The Haiku model is selected in .claude/settings.json (cheapest model)
#
# TOTAL ESTIMATED COST PER USE: < $0.001 (less than a fraction of a cent!)

Explain "$ARGUMENTS" in simple words that a 10-year-old can understand.
Use exactly 3 bullet points. One short sentence each.
Add one fun emoji per point. Be friendly! 🌟
