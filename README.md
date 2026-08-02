# RPO-Course-Study-Material
Manual Ultrasonic Testing NDT Level 2 Study Material

This web app is used as a study guide for the level 2 UT NDT Course.

The quizzes and notes will be based on the 2018 IAEA Training Guidelines in NDT Techniques manual for UT at level 2.

This web app will only serve as a guide and a supplementary resource for studying for the exam.
*_Do not treat at as a source of truth_*

# How to contribute
Generate a `quiz_data.json` based on the structure below:
```
[
    {
        "question": "question',
        "options": ["option 1",
                    "option 2",
                    "option 3",
                    "option 4"],
        "answer": "answer matches one of the strings in options array"
    }
]
```

Open a PR with the json and specify which section the quiz will be placed in.

# Disclaimer
All of the questions are generated using Google Gemini based on the IAEA textbook.

Feel free to open issues or PRs to address any discrepancies or wrong information in the quiz.