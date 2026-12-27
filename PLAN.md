# Samadhan Setu: 4-day plan

Start of every new chat with Claude: upload the latest zip and say "continue PLAN.md, day N".
Claude keeps no memory between chats here, and its workspace resets, so this file is the handover.

## Resources (all have a free option; check limits on each site before relying on them)
| Need | Use | Watch out for |
|---|---|---|
| Code | GitHub | Commit after each day |
| Database, login, storage, functions | Supabase Free | 2 active projects, 500 MB; pauses after a week idle |
| Sign-up emails | A custom SMTP provider (e.g. Brevo) | Built-in sender: about 2 per hour, team addresses only |
| Hosting | Vercel Hobby | Non-commercial use |
| Assistant | Gemini API free tier (OpenAI-compatible) | Free-tier content is used by Google to improve products: fictional test data only |
| Model training | scikit-learn on CPU (Claude's sandbox or Colab) | No GPU needed |

## Day 1: make the core work
- [x] Fix migration 2 syntax error (it could not be applied)
- [x] Generate the complaint draft when a grievance is saved
- [x] Whole-word English keyword matching; add bare Hindi "पेंशन"
- [ ] YOU: create GitHub, Supabase, Vercel accounts; run migration 1 then 2 in the SQL editor
- [ ] YOU: set VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY in Vercel (root directory: frontend) and deploy
- [ ] YOU: set Auth Site URL, redirect URLs and custom SMTP

## Day 2: model
- [ ] Claude: draft English, Hindi and Hinglish training examples for the 6 categories + needs_review
- [ ] YOU: write 50 test complaints in your own words and label them (never used for training)
- [ ] Claude: train a character n-gram + logistic regression classifier; compare with keywords on your 50
- [ ] Claude: export it to run without a model server; keep keywords as fallback; adopt only if it scores better
- [ ] Claude: add the database migration test to CI

## Day 3: site
- [ ] Claude: stop category change from overwriting an edited draft
- [ ] Claude: finish Hindi translation
- [ ] Claude: evidence upload (bucket and table already exist; add missing delete policies)
- [ ] Claude: account deletion
- [ ] Claude: point the assistant at Gemini (configurable base URL)
- [ ] Claude: test the password reset flow and fix if needed

## Day 4: verify and launch demo
- [ ] YOU: two-account isolation test and the checklist in docs/LAUNCH_READINESS.md
- [ ] YOU: open each official link and record the check date
- [ ] YOU + Claude: fix what fails, then update README and demo script

## Not in these 4 days
Document search with citations (RAG), live scheme data, eligibility engine, submitting to government
portals, legal (DPDP) review. Do not accept real citizen data before the legal review and isolation tests.
