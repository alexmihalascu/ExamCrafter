# ExamCrafter

ExamCrafter lets you practice for exams with your own question sets. Try it at [exam.mhlsq.ro](https://exam.mhlsq.ro). The interface is in Romanian.

![ExamCrafter](https://i.ibb.co/Hxv53KL/image.png)

## What it does

- Create question sets by hand or import them from JSON, CSV or Excel.
- Keep a set private, share it with people by email or make it public.
- Combine several sets into one quiz and choose how many questions it has.
- See your past results and how many quizzes you passed.

You sign in with Google. ExamCrafter is a progressive web app, so you can install it from the browser.

## Run it locally

You need Node.js and a [Firebase project](https://console.firebase.google.com).

1. Install the app:
   ```bash
   git clone https://github.com/alexmihalascu/ExamCrafter.git
   cd ExamCrafter
   npm install
   cp .env.example .env
   ```
2. In the Firebase console, enable **Google** under Authentication, then create a Firestore database and a Storage bucket.
3. Register a web app under Project settings and copy its configuration into `.env`.
4. Paste [`firestore.rules`](firestore.rules) into Firestore Database > Rules and [`storage.rules`](storage.rules) into Storage > Rules, and publish both.
5. Start it with `npm run dev`.

`npm run build` creates the production build. The same steps are available [in Romanian](SETUP.md).

## Import format

You can download a template in each format from the app. A JSON file is a list of questions:

```json
[
  {
    "intrebare": "Question text?",
    "varianta_a": "Option A",
    "varianta_b": "Option B",
    "varianta_c": "Option C",
    "raspuns_corect": "a"
  }
]
```

CSV and Excel files use the same names as column headers. Options go from `varianta_a` to `varianta_h`. If a question has several correct answers, separate them with commas, as in `a,c`.

## Built with

React, TypeScript, Vite, Material UI and Firebase (Authentication, Firestore and Storage).

## License

[MIT](LICENSE)
