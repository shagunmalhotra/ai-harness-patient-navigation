<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-home-ai-harness-for-a-patient-navigation-chat-dark.svg">
  <img src="assets/h-home-ai-harness-for-a-patient-navigation-chat-light.svg" height="66" alt="AI Harness for a Patient Navigation Chatbot">
</picture>


A markdown "harness": the instructions that guide an AI assistant to match a patient to the most appropriate healthcare service from a service registry, based on their needs, urgency and location.

**Program:** Master of Health Informatics, University of Toronto · Year 1, Fall 2026

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-home-what-it-does-dark.svg">
  <img src="assets/h-home-what-it-does-light.svg" height="50" alt="What it does">
</picture>


Given a patient's description and a registry of services, the assistant recommends a service and returns a structured output:

<p><img src="assets/field-service-name.svg" width="760" alt="Service_Name: Service, site and location, copied exactly from the registry"></p>

<p><img src="assets/field-why.svg" width="760" alt="Why: One sentence citing registry facts: service type, eligibility, access"></p>

<p><img src="assets/field-next-available.svg" width="760" alt="Next_Available: Standardized date and time (YYYY-MM-DD HH:MM)"></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-home-how-i-built-and-tested-it-dark.svg">
  <img src="assets/h-home-how-i-built-and-tested-it-light.svg" height="50" alt="How I built and tested it">
</picture>


1. Drafted the harness and ran it in Microsoft Copilot against the provided sample patients.
2. Created additional **synthetic** patient cases to test edge cases.
3. Diagnosed where the outputs went wrong and rewrote the instructions to be precise and unambiguous. See [CHANGES.md](CHANGES.md).
4. Reviewed the harness for clinical safety gaps. See [SAFETY-REVIEW.md](SAFETY-REVIEW.md).

**Key lesson:** vague instructions produce inconsistent outputs. Short, specific rules with an example pattern made the assistant far more reliable.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/h-home-files-dark.svg">
  <img src="assets/h-home-files-light.svg" height="50" alt="Files">
</picture>


- `harness.md`: the harness itself
- `CHANGES.md`: before and after for each instruction I rewrote
- `SAFETY-REVIEW.md`: risks I found and how I'd address them

> This is a course project, not a clinical tool. All test patients are synthetic.
