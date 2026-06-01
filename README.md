# Edumark Education Consultancy Website

A premium, fully responsive, and modern multi-page frontend website built for an education consultancy in Nepal, following the visual guidelines and layouts generated with Stitch.

## Features

- **Standardized Header & Footer**: Cohesive navigation with a dropdown for Destinations, a mobile drawer layout, and matching contact details in the footer.
- **Light/Dark Mode Toggle**: Fluid theme switching mapped to class-based Tailwind styling.
- **Study Spotlight (Australia)**: Beautiful pages showing tuition estimates, living expenses, visa pathways, and bento cards on studying in Australia.
- **Test Preparation Portal**: Comparison table for IELTS vs. PTE, active schedules toggled via custom tabs, and a mock test diagnostic scheduler form.
- **General Inquiry Forms**: Dynamic validation and interactive submission state animations with custom JavaScript.
- **Accreditation Logos & Branch Maps**: Standardized accreditations logo strip (ECAN, ICEF, MoEST) and Google Maps branches.

## Project Structure

- `index.html` - Home Page
- `about.html` - About Us Page (designed following the `academic_authority` guidelines)
- `australia.html` - Study in Australia Spotlight Page
- `test-prep.html` - Test Preparation Portal (IELTS & PTE)
- `contact.html` - Contact and Inquiry Page
- `website_strategy_plan.md` - Digital Strategy planning documentation
- `stitch_edumark_consultancy_digital_strategy/` - Original Stitch templates and screenshot assets

## How to Run Locally

You can preview the website using any local HTTP static server:

### Python
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your web browser.

### Node.js (npx)
```bash
npx browser-sync start --server --files "*.html, *.css"
```
