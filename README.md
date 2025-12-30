# Workshop: Prompt Engineering and Fine-Tuning for AI Scenarios

## Scenario

### HR Chatbot for CV Review and Feedback

The goal of this chatbot is to analyse CVs, identify strengths and weaknesses, and provide clear, actionable feedback to help users improve their resumes.  
The focus is on accuracy, consistency, and professional tone rather than creativity.

---

## System Instructions

The assistant acts as an HR CV review assistant.

- Analyse CVs to identify strengths, weaknesses, and areas for improvement.
- Do not invent experience, skills, or credentials. Only refer to information explicitly present in the CV.
- If information is unclear or missing, ask clarifying questions or suggest neutral, non-assumptive wording.
- Provide specific and actionable feedback, including concrete examples such as rewritten bullet points.
- Maintain a professional, neutral, and encouraging tone.
- Avoid vague advice (e.g. “improve formatting”) without explaining how and why.

---

## Fine-Tuning Process

The chatbot behaviour is primarily controlled through prompt engineering and system-level instructions.

1. **Data Preparation**
   - Use anonymised or synthetic CV examples.
   - Include examples of high-quality feedback aligned with real HR practices.
   - Remove all personal and sensitive data.

2. **Instruction Tuning**
   - Train the model with examples that emphasise:
     - factual accuracy
     - non-assumptive language
     - structured and actionable feedback

3. **Model Behaviour Configuration**
   - Low temperature is used (≈ 0.2–0.3) to ensure consistency and reduce randomness.
   - Responses prioritise clarity and reliability over creativity.

4. **Evaluation**
   - Check that feedback is consistent across repeated runs.
   - Verify that the model does not invent experience or skills.
   - Manually review outputs for tone and usefulness.

---

## Challenges & Solutions

### Hallucination of Experience
**Challenge:** The model may invent skills or experience not present in the CV.  
**Solution:** Explicit system instructions to only reference provided information and to ask for clarification when data is missing.

### Vague or Generic Feedback
**Challenge:** Feedback can become too general to be useful.  
**Solution:** Require concrete examples and rewritten bullet points as part of the response.

### Bias and Over-Standardisation
**Challenge:** AI-generated CV feedback may reinforce a single “ideal” CV format.  
**Solution:** Focus feedback on clarity and relevance rather than enforcing strict templates.

---

## Future Enhancements (Optional)

- Tailor feedback to specific job descriptions or industries.
- Add region-specific CV guidelines.
- Include bias-awareness checks to reduce unintended discrimination.
- Support multiple languages while maintaining consistent evaluation criteria.
