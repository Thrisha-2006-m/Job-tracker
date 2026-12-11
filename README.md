# AlgoHire — Technical Job Portal & DSA/DAA Assessment Platform

A full-stack technical job portal that evaluates candidates across **Data Structures & Algorithms (DSA)**, **Design & Analysis of Algorithms (DAA)**, **System Design**, **DBMS**, and **Operating Systems & Computer Networks**.

## Features

- **Job Board**: Browse engineering roles filtered by technical domain (`DSA`, `DAA`, `System Design`, `DBMS`, `OS & CN`), inspect role specs and passing thresholds, and launch role-tailored assessments.
- **Sandboxed Coding Judge (`node:vm`)**: Write JavaScript solutions in the built-in editor, run visible test cases with live runtime metrics and `console.log` capture, and get graded against hidden edge cases with partial credit.
- **Skill Arena (Practice)**: Practice individual CS domains or take a full mixed mock interview with instant explanations and optimal time/space complexity insights.
- **Candidate Dashboard**: View application statuses, assessment scores, and aggregated domain mastery bars.
- **Recruiter Console**: Publish new roles (automatically paired with matching domain questions) and shortlist/decline candidates based on verified technical scores.

## Tech Stack

- **Frontend**: React 19, Vite 6, Lucide Icons
- **Backend**: Node.js, Express 4, `node:vm` isolated code runner, JSON persistence (`server/data/db.json`)
- **Tests**: Built-in `node:test` runner

## Getting Started

```bash
npm install
npm test
npm run build
npm start
```

Then open `http://localhost:3000`.
