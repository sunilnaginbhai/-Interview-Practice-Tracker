# Interview Practice Tracker

Track interview questions by difficulty, category and progress. The dashboard includes daily goals, a weekly heatmap and a breakdown by topic.

## Try it

Use the [sample questions](./sample-questions.json) or add a question of your own. Move it from Pending to In Progress, mark it Completed and check the dashboard after reloading.

The [questions hook](./src/hooks/useQuestions.js) stores the list in browser local storage under `ipt:questions:v1`. Clearing site data can erase progress. See the [import and export helpers](./src/utils/exportImport.js) for the backup format.

[Project website](https://interview-practice-tracker-ebon.vercel.app)

## Run locally

```sh
npm ci
npm run dev
```

Run `npm run lint` and `npm run build` before publishing. Use `npm run preview` to inspect the production build locally.
