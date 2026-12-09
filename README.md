# skillifly ☾

> Don't just consume content. Turn it into skills you can actually prove.

A clickable prototype for a learning app. You collect resources on a topic (videos, articles, docs, notes), the app derives a concrete skill set from them, and you check yourself with mini quizzes. Skills you're unsure about, or haven't reviewed in a while, come back as review reminders.

I vibecoded this in a short sprint as a pitch prototype for a business simulation workshop. The goal was to make the idea tangible in a few minutes of demo, not to ship a finished product.

## How it works

1. **Create a topic**, e.g. "React Basics", with a learning goal
2. **Add resources**: YouTube, article, document or note
3. **Analyze**: the app generates a skill set from the topic, goal and resources
4. **Verify**: confirm a skill yourself or pass a mini quiz
5. **Review**: low-confidence or unverified skills show up as due for review

## Prototype scope

This is a demo, so some parts are deliberately simple:

- **Skill analysis is mocked.** `app/api/analyze` matches keywords against a small skill pool instead of calling an AI model
- **Quizzes are generic** (two self-assessment questions per skill)
- **No database.** Everything lives in local React state and resets on reload
- Two sample topics ship in `app/lib/mock.ts`

## Tech

Next.js (App Router) · React · TypeScript · Tailwind CSS

## Run it

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Structure

| Path | What it does |
| --- | --- |
| `app/page.tsx` | Landing page with the concept |
| `app/dashboard/` | Topic overview |
| `app/topic/[id]/` | Topic detail: resources, skills, quiz |
| `app/api/analyze/route.ts` | Mock skill analysis |
| `app/components/` | Header, resource form, skill list, quiz modal, topic card |
| `app/lib/` | Types, mock data, helpers |

## Ideas for a real version

- Replace the keyword matching with an LLM that extracts skills from the actual content
- Generate real quiz questions per skill
- Spaced repetition scheduling and a proper database
