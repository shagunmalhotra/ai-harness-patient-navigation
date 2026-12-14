# Changes made after testing

All changes were made to the **Output Format** section. Testing in Copilot showed the original instructions were too open-ended, so I made each one specific, with an exact pattern to follow.

## 1. `Service_Name`
**Before:** Identify the most appropriate healthcare service for the patient based on the service registry. Provide a clear and concise description of the recommended service and include the facility name or location.

**After:** Join every name and location field the registry gives for the chosen row, in this order, with ` — ` between them: (1) the service name, (2) the site, facility, practice or organization name if the registry has it in a separate column, (3) the location name (city, community or neighbourhood). Pattern: `Service Name — Site/Practice Name — City (Neighbourhood)`. Never stop after the first two parts when a location column exists. Skip a part only if the registry leaves it empty or repeats text already included. Copy all parts exactly as written in the registry; never use the patient's location. Blank if no service.

**Why:** outputs were dropping the location or paraphrasing names, which a patient couldn't act on.

## 2. `Why`
**Before:** Explain why the recommended service is appropriate for the patient's symptoms, clinical presentation and circumstances, using relevant registry information.

**After:** Exactly one sentence beginning "The registry identifies this service as…" that cites one or more registry facts in natural words (service type, conditions served, eligibility, status, availability, access method).

**Why:** answers were long and sometimes reasoned beyond the registry. Anchoring to registry facts keeps them short and verifiable.

## 3. `Next_Available`
**Before:** Provide the next available appointment time using the registry's availability information.

**After:** Registry date and time as `YYYY-MM-DD HH:MM` (24-hour). Convert spreadsheet serial numbers; never output a raw serial. For services available 24/7 or immediately (e.g., 9-1-1 or an emergency department), use the registry snapshot time as "now", in the same format. If the registry gives other wording such as walk-in, use it; if nothing is given, write "Not specified in registry".

**Why:** outputs mixed formats and sometimes showed raw spreadsheet numbers.
