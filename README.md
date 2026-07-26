# Task B — House of Korea Performance Audit & Demo

This folder contains the complete Task B deliverables for the Digital Heroes Web Development assessment.

## Contents

- **`diagnosis_report.md`**: Full technical diagnosis covering 6 root causes with evidence.
- **`prioritized_fix_list.md`**: Impact vs. Effort matrix with 4 explicit "What We Would NOT Fix" items.
- **`client_summary.md`**: A one-page non-technical executive summary.
- **`index.html` & `styles.css`**: The rebuilt, optimized hero section demo.
- **`assets/`**: The WebP image assets used for the demo.

## AI Usage Paragraph

For this task, I used AI tools (Gemini Pro) to generate the structural HTML and CSS for the hero demo section and to quickly draft the markdown formatting for the performance reports. I also used Python scripts assisted by AI to algorithmically crop the hero image to a 16:9 aspect ratio and apply an UnsharpMask filter to improve crispness. However, I manually reviewed and adjusted all the diagnostic data, specifically ensuring the reported field data (TTFB, LCP, file sizes) matched the actual downloaded source files rather than AI hallucinations, and I explicitly rejected AI suggestions to replace the entire Elementor stack, choosing instead to focus the recommendations on practical asset optimizations that make business sense.
