# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-11-19: Add city filter to housing dashboard

- **Asked:** "Pull the latest main first. Read AGENTS.md and docs/data_description_sheet.md. Add an interactive city dropdown filter that allows users to select a specific city or view all cities. Update the summary statistics based on the selected city. Keep the existing bar chart, website design, data source, and $10,000 exclusion rule. Test the filter and document our AI-assisted work in AGENT_LOG.md."
- **Agent produced:** Fast-forwarded the dashboard branch to the latest `origin/main`, added a city selector that updates the sales count, median and average for the selected city, preserved the all-city median bar chart and source citation, and kept the $10,000 minimum sale price rule. Replaced the external CSV parser dependency with a quote-aware browser parser so the CSV loads when external scripts are unavailable.
- **Checked or changed:** Opened the page in headless Chromium and selected Davis, CA, then returned to All cities. The all-city view showed 35,402 qualifying sales, a $410,000 median and a $509,951 average; Davis showed 941 qualifying sales, an $889,000 median and a $976,896 average; returning to All cities restored the initial figures. Independently computed Davis's figures from the CSV and confirmed the bar chart remained present.

## 2026-12-15: Implement Part 3 Housing Explorer

- **Asked:** "Implement Part 3 of my assignment, ensuring that all ten graded requirements are fully satisfied. Prioritize functionality, accuracy, usability, and a clean, professional appearance. The website should feel cohesive rather than like a collection of unrelated features. Make reasonable design improvements where necessary, but avoid adding unrelated features or unnecessary complexity.

First, synchronize the working branch with the latest main branch. Preserve all existing Q1–Q10 questions, calculations, charts, interactive controls, and the Insights section that was recently added manually through GitHub.

Add an Interactive Housing Explorer section and satisfy the following ten requirements:

1. **Filters and key numbers:** Add filters for city, sale year, number of bedrooms, and minimum and maximum sale price. Display median sale price and number of sales, updating automatically whenever the filters change.

2. **Map filter:** Add an interactive map showing city locations using the median latitude and longitude of each city's sales. Selecting a city on the map must update the city filter and related charts and key numbers.

3. **Range filter with a slider and number inputs:** Add a living-area range filter with a draggable minimum and maximum range slider and synchronized numerical inputs. Changes to either the slider or numerical inputs must automatically update the other.

4. **Home feature filter:** Add a garage filter with Any, Yes, No, and Unknown options. Missing values must be treated as Unknown, not No. Inspect the dataset to determine the correct field and encoding.

5. **Shareable filters:** Save the current filter settings in the page URL and restore them when someone opens a copied link. Verify that all relevant filter settings are preserved.

6. **Side-by-side comparison:** Allow users to select two cities and compare their median sale prices and number of sales side by side. Present the comparison clearly and consistently.

7. **Sortable table:** Include a results table with clickable column headers that sort results in ascending and descending order. Clearly indicate the active sorting direction.

8. **Responsive layout:** Ensure the entire website, including existing charts, tables, maps, and controls, adapts to desktop, tablet, and mobile screens. Nothing should require sideways scrolling on a phone.

9. **Light and dark modes:** Add a toggle that switches between light and dark modes. Ensure all charts, maps, tables, text, and controls remain readable in both modes.

10. **Data and Methods section:** Add a clearly titled section explaining the valid-price rule, how days on market is calculated, how missing values are handled, and any other relevant calculation rules. Cite the original dataset. Preserve the existing bar, slope, and line charts to satisfy the requirement of at least three different chart types across Q1–Q10.

Maintain a consistent color scheme, typography, spacing, and visual hierarchy throughout the website. Update the navigation so visitors can easily access the Housing Explorer, Q1–Q10, Insights, and Data and Methods sections.

Use the existing dataset. Do not modify the original CSV or change the existing graded answers. The new explorer filters must not affect the fixed Q1–Q6 answers or interfere with the existing Q7–Q10 controls.

After implementation:

- Test all ten required features individually.
- Test desktop, tablet, and mobile layouts.
- Verify map filtering, automatic updates, slider synchronization, URL restoration, city comparisons, table sorting, and light/dark modes.
- Verify that all existing Q1–Q10 charts and calculations remain functional and accurate.
- Confirm that both Insights responses and their comparison table remain intact.
- Check JavaScript syntax and run git diff --check.
- Provide a checklist confirming which of the ten requirements have been implemented and successfully tested.
- Report any limitations, errors, or unresolved issues.

Do not commit or push until I review the changes."
- **Agent produced:** Fast-forwarded `work` to `origin/main`; added a responsive Housing Explorer with city/year/bedroom/price/area/garage filters, coordinate-based clickable city points, live median/count cards, city comparison, URL-synced filters, a sortable paginated results table, and light/dark mode. Added the Data & Methods section and navigation while keeping the source dataset unchanged.
- **Checked or changed:** Confirmed `has_garage` contains only 0/1 values with no blanks in the source CSV. Independently recalculated Athens counts, means, medians and gaps. Compared the rendered page against `origin/main`: all ten existing answers and charts matched, and the Insights section remained identical. Browser checks covered all explorer controls, map selection, slider synchronization, URL restoration, comparison, ascending/descending sorting and pagination, Q7–Q10 interaction, themes, and 1365 px, 768 px and 390 px widths without horizontal overflow. JavaScript syntax and `git diff --check` passed. No commit or push was made.

## 2026-12-15: Improve Housing Explorer city map

- **Asked:** "Improve the existing interactive city map in the Housing Explorer section.

Before editing, synchronize the work branch with the latest origin/main, preserving all existing changes.

Make the following improvements:

- Add a recognizable geographic outline of the United States behind the existing city markers.
- Fix overlapping and cut-off city labels. Use hover tooltips or clickable labels to display city names clearly.
- Ensure nearby cities can still be selected individually.
- Preserve the existing functionality where selecting a city marker automatically filters the Housing Explorer and updates the key numbers and related results.
- Ensure the map is readable in both light and dark modes.
- Ensure the map adapts to mobile screens without horizontal scrolling.
- Keep the existing website color scheme and design.

Do not modify Q1–Q10, the Insights section, the dataset, calculation rules, or any unrelated features.

Test the updated map, city selection, filter synchronization, dark mode, and mobile responsiveness. Document the improvement in AGENT_LOG.md.

Keep the implementation simple. Do not commit or push until I review your changes."
- **Agent produced:** Fast-forwarded `work` to the latest `origin/main`; added a locally drawn contiguous-US outline, offset clustered markers with connector lines, and clear hover, keyboard-focus, and selected-city name feedback. Kept the median-coordinate calculation and city-filter behavior.
- **Checked or changed:** Browser-tested all 18 markers, Newberry and Savoy selection, synchronized city filter/count/median, hover name feedback, light/dark map colors, and a 375 px mobile viewport without horizontal overflow. JavaScript syntax and `git diff --check` passed. Q1–Q10, Insights, data and calculation rules were untouched; changes remain uncommitted.

## 2026-12-15: Design Round 2 presentation polish

- **Asked:** "Complete Design Round 2 of the assignment, focusing on typography, color palette, layout, and chart polish.

First, synchronize the work branch with the latest origin/main.

Make the following improvements:

1. Typography: Use Inter or another free, open-source font. Establish a consistent visual hierarchy for headings, body text, chart labels, and captions.
2. Color palette: Maintain the existing professional green and gold color scheme. Use consistent colors across charts, maps, and controls in both light and dark modes. Highlight the correct cities in Q1, Q7, and Q8, including all tied cities.
3. Layout and spacing: Improve alignment, section separation, padding, and spacing throughout the website. Maintain responsiveness on desktop, tablet, and mobile.
4. Chart polish: Ensure every chart has a clear title, appropriate axis labels, properly formatted numbers, readable tooltips, and no overlapping or truncated labels. Remove unnecessary decimal places from currency values where appropriate. Ensure all charts remain readable in dark mode.

Preserve all existing calculations, Q1–Q10 answers, Insights, Housing Explorer functionality, and the improved interactive map from Round 1. Do not modify the original dataset.

Test the changes in light and dark modes and at desktop and mobile screen sizes. Document the improvements in AGENT_LOG.md.

Report the changes and testing results. Do not commit, push, or merge yet."
- **Agent produced:** Fast-forwarded `work` to `origin/main`; bundled the open-source Open Sans font with its Apache 2.0 license for reliable local use. Added a consistent type hierarchy, spacing rules, and shared green, sage, and gold chart colors for both themes. Adjusted chart label padding and currency formatting to remove unnecessary trailing zeros.
- **Checked or changed:** Verified local font loading, ten rendered charts, Q1/Q7 winner highlighting and both tied Q8 highlights, light/dark chart and map colors, currency labels, and desktop/tablet/mobile layouts without horizontal overflow. No browser errors occurred. JavaScript syntax and `git diff --check` passed. Source data, Q1–Q10 calculation logic, Insights, and explorer filters were not modified; changes remain uncommitted.

## 2026-12-15: Design Round 3 rubric polish

- **Asked:** "Sync the work branch with the latest origin/main before making changes.

Complete Design Round 3, focusing on the remaining Part 4 rubric requirements:

- Style all dropdowns, number inputs, sliders, and buttons consistently with the existing design in both light and dark modes.
- Replace text arrow characters in sortable table headers with proper SVG sorting icons that indicate the active column and sorting direction.
- Ensure controls have clear hover and keyboard focus states.
- Verify that all charts have appropriate titles, axis labels, readable tooltips, and no overlapping or clipped labels.
- Ensure there is a loading message while data loads and a friendly message when filters return no matching sales.
- Verify the browser tab title, consistent capitalization, and absence of placeholder text.
- Fix the favicon 404 if necessary.
- Test desktop, tablet, and mobile layouts in both light and dark modes.

Preserve the existing color palette, typography, calculations, dataset, Q1–Q10, Insights, map, and all Part 3 functionality.

Keep the improvements focused on the rubric. Document the changes and testing in AGENT_LOG.md.

Do not commit or push until I review your changes."
- **Agent produced:** Fast-forwarded `work` to the latest `origin/main`. Added cohesive light/dark styles and hover/focus states for form controls, range sliders, and buttons; replaced table sort arrows with inline SVG direction icons and accessible sort state; added a clear empty-results table message, refreshed the browser title, and added a local SVG favicon.
- **Checked or changed:** Verified JavaScript syntax and `git diff --check`; loaded the page and dataset in Chromium with no runtime errors or failed requests. Confirmed the loading status and loaded count, 10 rendered charts with chart titles and tooltips, ascending/descending accessible sort state, and the no-results guidance. Tested 1365 px, 768 px and 390 px widths in light and dark modes without horizontal overflow. Checked the dark dropdown visually; caught and corrected a repeated-chevron rendering issue during visual QA. No placeholder attributes or text were found. Source data, calculations, Q1–Q10, Insights, map, and explorer behavior were preserved; changes remain uncommitted.
