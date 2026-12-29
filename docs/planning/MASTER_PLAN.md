# DatingUTH — Master Plan v1.2

Status: draft, 2026-12-29. Confirmed requirements are distinguished from proposals. No production implementation yet.

## 1. Product vision
Independent student project / potential mini startup inspired by DatingVNU (competitor features and adoption not yet verified). A mobile-first web application for dating and campus connections, with a recommendation engine and illustrated animated Campus World. Free initial release proposed. Native mobile app later.

## 2. Confirmed constraints
- Sign-in restricted to email addresses under @ut.edu.vn.
- All personal profile data is voluntarily entered by users.
- No access to university databases, student portal, student lists or passwords; no scraping student records.
- Campus Map should use distinct illustrated animated representations of UTH campuses, based on real architecture.
- No claim of official affiliation with UTH.

## 3. Eligibility and authentication
Proposed MVP: adults 18+ only. Some first-year students may be 17; any future non-dating mode for minors requires separate safeguards and age-separated access. Email ownership does not prove age, student status or identity. Verify actual campus email policy, deliverability and a proportionate age assurance mechanism before launch. Enforce exact normalized domain server-side, OTP expiry, retry limits, session security and periodic eligibility review. OAuth only if supported by school provider; never request school passwords. Obtain consent before collecting profile data.

## 4. User journey
Landing → email sign-in → OTP verification → age eligibility → consent → profile setup → interests/preferences/campuses → discovery → mutual like → match → chat. Users may unmatch, report, block, hide or delete profiles.

## 5. Data model and collection
Required proposed fields: verified email (private), display name, birth date (private; display computed age), photo, interests, connection goal, matching preferences (private). Optional: bio, gender, major, faculty, cohort, height, self-described personality, MBTI, lifestyle, activities and campuses. Optional fields may be hidden. Avoid collecting student ID, legal name, national ID, phone, home address, class schedule or precise GPS unless a separately justified requirement is approved. Do not infer sensitive traits. Sensitive preferences require appropriate consent and access controls.

Data sources: authentication metadata, user-generated profiles/photos, and permitted interaction events (like/pass/match). Use synthetic data only for development. No real student dataset is needed to start.

## 6. Scope and release priorities
| Version | Features |
|---|---|
| V1 | Auth/OTP, age gate, consent, onboarding, profile and photos, interests, preferences, campus selection, discovery, like/pass, mutual matching, simple recommendations, chat, notifications, privacy controls, block/report/unmatch, moderation dashboard, account deletion, illustrated campus map |
| V2 | Secret Crush, optional AI icebreaker, friendship/study modes subject to safety review, advanced filters, map directions, privacy-preserving campus statistics |
| V3 | Opt-in blind date, events, moderated confessions, seasonal map themes, advanced recommendations |
| V4 | Native Android/iOS, potential multi-university expansion subject to approvals |

If solo development is constrained, reduce animation and recommendation complexity first, not safety controls. Mutual likes must create at most one match transactionally. Chat access requires active match and no blocks; unmatch/block revokes access immediately.

## 7. Campus World
A distinct miniature illustration of each campus, consistent camera angle, palette, scale and lighting. Campus World is proposed as default, optional geographic Real Map for actual directions. Artwork may be non-geographic and must be labeled illustrative. Pan, zoom, select, highlight, camera transition, information card and Explore Campus. Campus selection is optional, self-reported, supports multiple campuses and visibility controls; only discover users who opted into campus discovery. Never reveal hidden campus membership indirectly via filters or counts. No real-time location, movement history, exact distances or presence indicators. Aggregate statistics only with suitable minimum cohort thresholds and anti-inference protections.

Candidate locations (unverified research leads): Võ Oanh (02 Võ Oanh), An Khánh (10 đường số 12), Tô Ký (70 Tô Ký), Đào Trí (33 Đào Trí), Vũng Tàu (17 đường 3 tháng 2), Bình An–Đồng Nai (education center). Verify official names, addresses, coordinates and active status before use. See [research prompt](../design/CAMPUS_WORLD_RESEARCH_PROMPT.md).

Art direction not finalized: cozy isometric anime / 2.5D is a proposal. Animation: ambient clouds, foliage, decorative hearts, camera motion; day/night and seasons optional. Decorative people are not actual users.

## 8. Recommendation system
Filter eligibility first: age, verified status, profile visibility, mutual preferences, blocks and opt-in campus filters. Encode interests, calculate similarity and rank eligible candidates. Start with rule-based filtering, weighted scoring and content-based cosine similarity. No training required for first release. Optional experimental formula S=0.30I+0.20P+0.20G+0.10L+0.10A+0.10C for interests, personality, goals, lifestyle, activities and campus. Campus weight only if appropriate to user preference; renormalize for missing features and avoid double-counting. Scores are similarity indicators, not probability of romantic success. Validate against user feedback; do not infer sensitive attributes or train on private chats by default. Collaborative/hybrid filtering only when enough appropriate consented interaction data exists.

## 9. UI/UX
Mobile-first responsive design; light/dark options proposed. Branding, palette, fonts, logo and art style require owner approval. Navigation: Discover, Campus, Matches, Chat, Profile.
Screens: landing, about/FAQ, login/OTP, age check/consent, onboarding, profile setup, interests/preferences, campus world/card, discovery/profile detail, match celebration/list, chat list/room, notifications, profile/edit/settings, privacy/report/block, terms/privacy, admin users/reports/analytics. Support keyboard navigation, screen readers, reduced motion and low-end devices.

## 10. Proposed architecture
- Next.js + TypeScript, Tailwind CSS, shadcn/ui, Motion.
- FastAPI modular monolith (including recommendation engine), NumPy/Pandas/scikit-learn.
- Supabase Auth, PostgreSQL with RLS, Realtime, private Storage.
- SMTP/email provider; verify deliverability first.
- SVG/WebP + CSS/GSAP for illustrated map; optional MapLibre with licensed tile provider for geographic mode.
- Docker, GitHub Actions, Pytest, Playwright, OpenAPI.
- Proposed Vercel frontend, Cloud Run backend, Sentry with personal-data scrubbing; verify cost, data location and policies.
- No microservices or 3D engine required in MVP. Stack not final.

Client → authenticated API / restricted Supabase services → database/storage. Enforce access rules server-side and through RLS; never expose privileged keys in browser.

## 11. Database outline
Auth users (provider-managed), profiles, email/age eligibility metadata, photos, interests, user_interests, preferences, campuses, user_campuses, likes, passes, matches, conversations, conversation_members, messages, notifications, blocks, reports, moderation_actions, privacy_consents, audit_logs; recommendations only if justified.
campuses: id, official_name, address, lat/lon, description, image/asset reference, source, active flag.
user_campuses: user_id, campus_id, is_primary, is_visible, created_at; composite unique key; enforce visibility. Detailed ERD, constraints, API contracts and migrations remain to be designed.

## 12. Privacy, security and moderation
OTP rate limits, secure sessions, HTTPS, RLS, authorization, admin MFA/RBAC, audit logs, private image buckets and expiring URLs, strip EXIF, upload validation, backups and recovery tests, secrets management, account deletion and retention rules. Limit admin access to necessary report evidence with logged justification; no unrestricted chat browsing. Define reporting response process, spam controls, suspension/appeal, incident response. No real data in GitHub. Do not launch without privacy/legal review (including applicable Vietnamese personal data rules), age assurance and campus brand/photo permissions. No location tracking.

## 13. Roadmap (12 weeks indicative, not a commitment)
| Week | Deliverable |
|---|---|
| 1 | Competitor research, student demand survey, OTP feasibility, campus architecture research |
| 2 | PRD, user stories, scope, safety/age/privacy decisions |
| 3 | Approved branding, design system, campus art prototype |
| 4 | ERD, API specification, security architecture |
| 5 | Auth and profiles |
| 6 | Discovery, campus selection, like/pass |
| 7 | Transactional matching and chat |
| 8 | Recommendation baseline and campus world integration |
| 9 | Functional integration |
| 10 | Moderation, privacy and security checks (built throughout) |
| 11 | Testing and closed alpha |
| 12 | Closed beta/release candidate if launch gates pass |

## 14. Testing and evaluation
Unit/integration/E2E, OTP failures, auth bypass, cross-user data access, hidden campus inference, block/unmatch races, duplicate matches, file abuse, account deletion, reduced motion, mobile performance, backup restoration. Evaluate activation, verification completion, match rate, chat starts, retention, coverage/diversity, latency/errors, report handling; Precision@K/Recall@K/NDCG@K only with meaningful feedback labels. Proposed survey 100+, alpha 20–30, beta 50–100, launch goal 500 registrations; not forecasts.

## 15. Planned repository
frontend/, backend/app/recommendation/, backend/tests/, ai-engine/ (notebooks and synthetic data), database/migrations/, database/policies/, infrastructure/, docs/planning/, docs/research/, docs/design/, docs/architecture/, docs/api/, docs/security/, .github/workflows/, .env.example, .gitignore, README.md. No source scaffold yet; no license chosen.

## 16. Risks and release gates
Email deliverability, age misrepresentation, non-student accounts, harassment, privacy leakage, low user density, unvalidated recommendations, cloud costs, asset/brand rights and limited moderators. Validate before deployment. Public release requires passed safety tests, reliable verification, sufficient moderation capacity, data policies and owner approval.

## 17. Current state and next actions
Concept and data constraints agreed. Master plan is a draft. Campus artwork required, style not approved. Research DatingVNU, survey demand, verify campus list and architecture from authoritative sources, test OTP, settle age assurance/privacy/brand rights and budget. Approve requirements and art direction before coding or generating official assets.
