# CalmNest

[Open the live demo](https://calmnest-main.vercel.app/) · [View the dashboard](https://calmnest-main.vercel.app/dashboard)

CalmNest is a web app for daily mental wellness check-ins. Users can take a short questionnaire, try a guided breathing exercise, or review recent mood estimates on a dashboard.

## Try the demo

Start with [Breathing Exercises](https://calmnest-main.vercel.app/breathe). Choose a technique and follow the on-screen prompts. Then open the dashboard to see how CalmNest organizes breathing activity, mood history, and questionnaire scores.

To explore the questionnaires, use fictional responses. Avoid entering names, medical records, or other sensitive information in the public demo.

## Features

| Feature | What you can do |
| --- | --- |
| [Mood detection](https://calmnest-main.vercel.app/emotion) | Try an optional camera-based check-in that estimates facial expressions in the browser. |
| [PHQ-9](https://calmnest-main.vercel.app/phq9) and [GAD-7](https://calmnest-main.vercel.app/gad7) | Reflect on symptoms of depression and anxiety over the past two weeks. |
| [Guided breathing](https://calmnest-main.vercel.app/breathe) | Choose a breathing technique and follow a guided session. |
| [Jaya](https://calmnest-main.vercel.app/chatbot) | Start a conversation with the CalmNest chatbot using a suggested prompt or your own message. |
| [Wellness dashboard](https://calmnest-main.vercel.app/dashboard) | Review recent check-ins, questionnaire scores, and charts of mood history and screen time. |

## How the web interface works

- **JavaScript and Tailwind CSS** provide the interactive controls and responsive page layouts.
- **face-api.js** powers the browser-based facial expression check. This optional feature requires camera permission.
- **Chart.js** displays recent emotion estimates and weekly screen time on the dashboard.
- **Vercel** hosts the public demo.

## Local development

The complete source for the deployed app is missing from this repository. Use the live demo to explore CalmNest. The existing setup and deployment files belong to a different project and should not be used to run CalmNest.

## Health and privacy

CalmNest supports personal reflection. Facial expressions can be ambiguous, and questionnaire scores alone cannot establish a diagnosis. For medical advice or treatment, consult a qualified healthcare professional. The chatbot cannot provide emergency assistance.
