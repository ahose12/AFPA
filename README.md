# AFPA — America First. Politics After.

A static, GitHub Pages-ready prototype for a nonpartisan civic intelligence platform.

## Included
- Location-oriented civic dashboard
- Federal, state, and local representative cards
- Hidden-party / reveal-party experience
- Blind policy-match quiz
- Transparent policy-alignment scoring demo
- Issue intelligence with "who can actually change this?"
- Local meetings, votes, and public-hearing feed
- Filters for government body, meeting type, and time window
- Responsive mobile design
- Modal detail views
- Clear demo-data disclaimer

## Deploy to GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html`, `styles.css`, and `app.js` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose your main branch and `/ (root)`, then save.

No build step is required.

## Important: demo data
All politician, vote, bill, and meeting records in this prototype are illustrative. They are intentionally labeled as demo content.

## Production data integrations to add
Suggested architecture:

- **Federal:** Congress.gov API for members, bills, sponsors, cosponsors, summaries and legislative activity.
- **Alabama Legislature:** official Alabama legislative records for bills, sponsors, actions, and roll calls.
- **Meetings:** Alabama Open Meetings portal plus county/city/school-board sources.
- **District lookup:** geocode address, then map coordinates to congressional/state/local districts.
- **Local sources:** county commissions, municipal councils, school boards, planning/zoning boards and authorities. Expect PDFs and inconsistent formats.
- **Backend:** Supabase or another server-side service for ingestion, normalization, user accounts, saved issues, notifications, and policy-match history.

## Recommended production data model
- users
- addresses / jurisdictions
- officials
- offices
- districts
- bills
- bill_actions
- votes
- vote_positions
- meetings
- agenda_items
- hearings
- issue_tags
- politician_positions
- source_documents
- policy_questions
- user_policy_answers
- match_scores

## Policy-match guardrails
Keep three evidence layers separate:
1. What the official says — sourced platform/public statement.
2. What they sponsored — legislation introduced/cosponsored.
3. How they voted — roll-call record.

Never infer a politician's position without evidence. Every score should be explainable and linked to source records.


## Money & Influence layer

Official profiles include an illustrative Money & Influence panel. In production, keep these concepts separate:

- Campaign contributions / PAC support: source from official FEC records for federal races and Alabama Secretary of State campaign-finance filings for Alabama races.
- Industry / interest grouping: categorize donors transparently and retain the underlying contributor records.
- Lobbying activity: display registered lobbying clients, issues, and expenditures separately from campaign donations.
- Vote linkage: show relevant issue overlap as correlation/context only; never claim a donation caused a vote unless a reliable source establishes that fact.

Every production dollar amount should carry a reporting period, source URL/document, filing date, and whether the amount is direct, PAC, party committee, independent expenditure, or another legally distinct category.
