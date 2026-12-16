---
title: Teacher Reflection Questions
layout: page
date: 2026-10-15 16:30 -0700
description: Learn how to use Teacher Reflection Questions to study how teachers review and grade student work in WISE.
---

## Overview

The **Teacher Reflection Questions** feature enables educational researchers and curriculum designers to embed targeted reflection prompts directly within the WISE Grading Tool. As teachers review, score, and provide feedback on their students' work, they can be prompted to answer questions about their evaluation thought processes, pedagogical decisions, and observations of student understanding.

Unlike post-instruction surveys or retrospective interviews, Teacher Reflection Questions capture teacher thinking **in-situ**—at the exact moment teachers are actively inspecting their students' submissions. This provides researchers with high-fidelity, contextual insights into how teachers interact with and make sense of student artifacts and the grading tool itself.

![Teacher Reflection Questions in the Grading Tool](teacher-reflections.png)
*Figure: The Teacher Reflection Questions panel displayed in the Grading Tool while reviewing student work.*

---

## Why Use Teacher Reflection Questions?

Researchers studying teacher practice, formative assessment, and digital tool adoption can use this feature to explore questions such as:

- **Assessment Criteria & Rubric Application:** What evidence in student work do teachers prioritize when assigning scores or feedback?
- **Misconception Detection:** How effectively do teachers identify student alternative ideas or misconceptions when viewing aggregate or individual responses?
- **Instructional Decision-Making:** How do teachers plan to adjust upcoming classroom activities or discussions based on the work they just reviewed?
- **Feedback Strategies:** Why do teachers choose to provide written feedback to certain students and what guides their feedback phrasing?
- **Grading Tool Usage Patterns:** How does reviewing student work in different modalities (e.g., drawings, tables, open responses, AI-assisted dialogues) affect teacher reflection and assessment behavior?

Because reflection entries are linked directly to classroom runs, periods, steps, and individual components, qualitative reflections can be seamlessly cross-referenced with quantitative grading logs, scores, and student performance data.

---

## Teacher Experience in the Grading Tool

When a teacher accesses the Grading Tool for a classroom run:

1. **Integrated Prompt Display:** If a component has been authored with reflection questions, a **Teacher Reflection** expansion panel appears within the component summary view.
2. **Open by Default:** The reflection panel is expanded by default to draw the teacher's attention as they begin reviewing student submissions for that component.
3. **Seamless Auto-Saving:** As teachers type their thoughts in the reflection response field, answers are debounced and automatically saved in the background. Real-time notifications (**"Saving..."** followed by **"Saved"**) provide visual confirmation without interrupting grading flow.
4. **Per-Period and Per-Run Scoping:** Responses are tied to the teacher's workgroup, classroom run, and class period, allowing teachers to record distinct observations across different class periods if needed.

---

## Configuring Teacher Reflection Questions

Curriculum authors and researchers can configure reflection questions for any component in a unit using the WISE Authoring Tool:

1. Open the project in the **WISE Authoring Tool**.
2. Navigate to the step and component you wish to study (e.g., Open Response, Multiple Choice, Table, Draw, AI Chat, etc.).
3. In the component editor, navigate to the **Advanced** tab and select the **General** sub-tab.
4. Scroll to the **Teacher Reflection Questions** section.
5. Click **Add Question** and type the reflection prompt in the text area (prompts support up to 5,000 characters).
6. To remove a prompt, click the **Delete** button. A confirmation modal will appear to prevent accidental deletion.
7. Click **Save** to persist the unit changes.

You can configure one or multiple reflection questions on any individual component where teacher reflections are desired.

---

## Example Research Prompts

Depending on your study goals, you can author prompts that target various aspects of teacher assessment and pedagogical reasoning:

| Research Focus | Example Reflection Prompt |
| :--- | :--- |
| **Patterns of Understanding** | *"What patterns of student thinking or common misconceptions stood out to you as you reviewed these responses?"* |
| **Scoring Justification** | *"What specific criteria or indicators in the student work helped you differentiate between higher and lower scores?"* |
| **Formative Action** | *"Based on what your students wrote here, what is one topic or concept you plan to revisit with the class tomorrow?"* |
| **Feedback Decisions** | *"How did you decide which students needed individualized feedback on this step, and what kind of guidance did you focus on?"* |
| **Tool Utility** | *"Did reviewing student responses on this step change or confirm your expectations about how well students understood this activity?"* |

---

## Data Structure and Data Access

Teacher reflections are stored in the backend database within the `teacher_reflections` table and can be queried for research analysis.

### Captured Data Fields

Each reflection record captures:

- **`runId`**: The classroom run identifier.
- **`periodId`**: The specific class period / group ID.
- **`nodeId`**: The step ID within the WISE unit.
- **`componentId`**: The specific component ID within the step.
- **`componentType`**: The component type (e.g., `OpenResponse`, `MultipleChoice`, `Draw`).
- **`questionId`**: The unique identifier for the reflection prompt.
- **`questionText`**: The exact question prompt presented to the teacher.
- **`answerText`**: The teacher's written reflection response.
- **`answeredByWorkgroupId`**: The teacher workgroup ID associated with the response.
- **`createdAt` / `updatedAt`**: Timestamps recording when the response was first created and last modified.

### Retrieving Reflection Data

Researchers with server or database access can export data directly from the `teacher_reflections` table. Additionally, the backend provides REST endpoints used by the grading client:

- `GET /api/teacher/reflection?runId={runId}&periodId={periodId}&nodeId={nodeId}&componentId={componentId}`: Retrieves reflection questions and saved answers for a specific component in a run period.
- `PUT /api/teacher/reflection/answer`: Saves or updates a teacher's reflection answer (requires grading permissions for the run).

By pairing reflection responses with student work timestamps, grades, and teacher feedback timestamps, researchers can construct rich timelines of teacher assessment workflows and decision points.
