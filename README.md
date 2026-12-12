# Pen-Up

**A live AI tutor that watches you solve on paper and catches your first wrong step.**

Built for the iQOO Builders Cup, India Edition. Track: Smart Education.

---

## The problem

Most students in India solve problems on paper, not on screens. When they get stuck, they either wait days for a teacher or photograph the question into an app that gives the full solution. They copy it, feel they understood, and repeat the same mistake in the exam.

Learning happens at the moment of the first wrong step, and no tool is present at that moment.

## The solution

Pen-Up turns a phone on a stand into a tutor that sits beside the student.

1. The student props the phone over their notebook and solves a problem normally, on paper.
2. The camera reads the handwriting live, line by line.
3. The AI follows the reasoning and detects the first line where it goes wrong.
4. It speaks a hint in the student's language that points at the mistake without revealing the answer.
   Example: "Check line 3. What is the sign of the torque here?"
5. Over time it builds a map of the student's recurring error types (sign errors, unit mistakes, formula misuse) and produces a weekly report.

## Why the phone is central

| Phone capability | How Pen-Up uses it |
|---|---|
| Camera | Reads handwritten work live |
| Voice | Gives hints and takes spoken doubts in English, Hindi or Marathi |
| On-device AI | Works offline and keeps the student's notebook private (useful in hostels and low-network areas) |
| Sensors | Detects long idle gaps (stuck) versus fast writing (confident) to decide when to step in |

## What is new

Existing tools are answer-first and work after the student is already stuck. Pen-Up is hint-first and works in real time. It protects the student's own thinking and turns every mistake into data.

## Who it is for

- JEE, NEET and board-exam students
- Later: classrooms, where teachers can see which steps the whole class gets wrong

## Prototype plan (Dec 16 to 20)

Scope: one chapter (Kinematics) to keep the demo focused.

1. Capture a frame from the phone camera every few seconds.
2. Send the frame to a vision-capable AI model that transcribes the handwritten steps and returns the first incorrect line.
3. Use a hint prompt that forbids revealing the final answer.
4. Read the hint aloud with text-to-speech.
5. Log the error type for the weekly mistake report.

## Future scope

- Teacher dashboard
- More subjects, exams and languages
- Exam mode that analyses timed practice
- Natural-language chat and voice doubts

## Status

Idea stage. Prototype in progress.
