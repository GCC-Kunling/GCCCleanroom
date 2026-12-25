# Get a Quote Page Requirements — GCC Cleanroom

**Version:** 1.0  
**Date:** 2026-12-25  
**Status:** Approved planning specification; implementation requires separate explicit authorization.  
**Website:** https://gcccleanroom.com/  
**Target URL:** https://gcccleanroom.com/get-a-quote/

## 1. Purpose and page role

Create a standalone, conversion-focused project inquiry page for GCC Cleanroom.

The page must serve visitors who want to discuss or request a quotation for a cleanroom project, system, equipment package or related project scope. It is not a replacement for the general Contact page.

The required distinction is:

- **Contact**: general company contact information, business correspondence and non-project inquiries.
- **Get a Quote**: structured project information collection and quotation-related lead generation.

The existing `/get-a-quote/` URL has been reported to redirect (301) to `/contact/`. The required end state is a directly accessible, independently published Get a Quote page at the existing URL. Do not create a new URL or leave the current redirect in place.

## 2. Authorization and workflow

This document defines the approved planning requirements only. **It does not itself authorize changes to the live WordPress website.** Obtain explicit implementation authorization before creating, editing, publishing, changing redirects, installing plugins or modifying form/email settings.

Required workflow:
1. Inspect the current Contact page, existing redirect, WordPress theme, plugins, forms, privacy policy and current page assets.
2. Prepare/confirm the implementation against this specification.
3. Implement only after separate authorization.
4. Test the live page and actual form delivery.
5. Report verified results and record the implementation in `06-operations/`.

Do not modify unrelated pages, navigation, product drafts or site settings as part of this task.

## 3. Brand and visual direction

- Follow the existing GCC Cleanroom website design and Twenty Twenty-Five block theme.
- Primary brand accent: GCC red `#E62129`.
- Supporting palette: white, light blue and cool gray.
- Visual character: professional B2B, clean, modern, engineering-oriented and trustworthy.
- Use responsive, editable WordPress blocks; do not make the page a single flattened image.
- Use the original GCC logo asset without redrawing, distorting or changing its proportions.
- Use relevant cleanroom engineering, project consultation and facility imagery.
- AI-generated images may be used as conceptual illustrations only. They must not be represented as actual GCC factory photographs, products, customer sites or completed projects.
- Keep the form prominent and easy to use on mobile. Avoid excessive decorative sections that distract from inquiry completion.

## 4. SEO specification

- **URL:** `/get-a-quote/` (preserve this exact path).
- **SEO title:** `Get a Cleanroom Project Quote | GCC Cleanroom`
- **H1:** `Get a Quote for Your Cleanroom Project`
- **Meta description:** `Request a cleanroom project quote from GCC Cleanroom. Share your project type, industry, area and requirements for modular cleanroom systems, design and construction.`
- **Canonical:** `https://gcccleanroom.com/get-a-quote/`
- One descriptive H1, logical H2/H3 hierarchy and unique metadata.
- Use relevant terms naturally, including cleanroom project quote, cleanroom quotation and cleanroom project inquiry. Do not keyword-stuff.
- Provide descriptive image alt text based on the actual image.
- The page should be indexable and included in the XML sitemap after publication.
- Do not add duplicate URLs, unnecessary query-parameter indexation or conflicting canonicals.

## 5. Required page structure

### Section 1 — Hero

**H1:** Get a Quote for Your Cleanroom Project

Suggested supporting copy:

“Planning a new cleanroom or upgrading an existing facility? Tell us about your project requirements. GCC Cleanroom can help you explore suitable cleanroom systems, configurations and project solutions.”

Primary CTA: **Submit Your Project Inquiry**

The CTA should scroll to the inquiry form on the same page.

Visual direction: a professional cleanroom engineering/project consultation scene. Do not use a product-specific Hardwall Cleanroom hero as the page's main message.

### Section 2 — What We Can Help You With

Introduce relevant GCC cleanroom project scopes using four concise cards:

1. **Modular Cleanroom Systems**
2. **Cleanroom Design & Planning**
3. **Cleanroom Equipment & Components**
4. **Cleanroom Construction & Installation**

Describe GCC's actual scope accurately. Do not imply GCC manufactures every integrated equipment item or component. Distinguish in-house work from sourced products, coordinated supply and project-dependent integration where relevant.

### Section 3 — Project Information

Explain that the information helps GCC understand the project scope and prepare a relevant response. Visitors may submit basic information first and provide drawings/specifications if available; a complete design package must not be a prerequisite for initial contact.

### Section 4 — Project Inquiry Form

The form is the primary conversion element. Keep it clear, logically grouped and usable on mobile.

**Required fields**
- Full Name
- Company Name
- Business Email
- Country / Region
- Project Type
- Project Description

**Optional fields**
- Phone / WhatsApp
- Industry
- Estimated Cleanroom Area
- Required Cleanliness Class
- Project Status
- Expected Project Timeline
- Additional Requirements
- Drawing / Specification File Upload, only if the existing form system securely supports uploads.

**Project Type options**
- New Cleanroom Project
- Modular Cleanroom
- Prefabricated Cleanroom
- Cleanroom Renovation / Upgrade
- Cleanroom Equipment & Components
- Other

**Industry options**
- Pharmaceutical
- Medical & Healthcare
- Laboratory
- Semiconductor & Electronics
- Food & Beverage
- Other

**Project Status options**
- Initial Planning
- Design Stage
- Budget Evaluation
- Ready for Quotation
- Other

Submit button: **Submit Inquiry**

#### Form functionality and privacy requirements

- Inspect and reuse an existing suitable WordPress form solution where possible. Do not install a new plugin without checking the existing plugin stack and obtaining authorization if installation is required.
- Validate required fields and email format on the server side as well as in the browser where supported.
- Send inquiry notifications to the approved public contact email: `jim@gzkunling.com`.
- Preserve submitted data securely and restrict access to authorized administrators.
- Show a success message only after the form system confirms successful submission. Never simulate success.
- Show clear validation and delivery error messages.
- Add spam protection using the existing supported form system.
- Add a privacy consent checkbox linked to the existing Privacy Policy. Do not invent a privacy policy URL; verify the live URL first.
- If file upload is implemented, restrict file types and sizes, validate uploads server-side, prevent executable files and store files in a non-public or access-controlled location where the platform supports it. If secure upload cannot be confirmed, omit the upload field and invite visitors to share files after initial contact.
- Do not promise confidentiality, response times or data handling practices beyond the published privacy policy and actual system configuration.
- Verify notification delivery to `jim@gzkunling.com` with a real test submission. Check spam/junk and mail delivery logs if needed.

### Section 5 — What Happens After You Submit

Show a simple three-step process:

1. **Project Information Received**
2. **Requirements Review**
3. **Follow-up & Project Discussion**

Do not promise a fixed response time unless GCC has formally confirmed one. Do not imply a quotation is automatically generated by submitting the form.

### Section 6 — Helpful Information to Prepare

Encourage visitors to provide available information such as:
- Floor plans or layout drawings
- Cleanroom dimensions or estimated area
- Required cleanliness classification or target
- Process and equipment information
- HVAC or environmental requirements
- Project location and expected scope

State clearly that visitors can submit an inquiry even if some details are not yet available.

### Section 7 — Final CTA

**Heading:** Let's Discuss Your Cleanroom Project

Suggested text:

“Share your project requirements with GCC Cleanroom to start the discussion.”

CTA: **Submit Your Project Inquiry**

The CTA should link/scroll to the form, not to the Contact page.

## 6. Contact page integration

Keep the existing `/contact/` page and its general contact information/functions intact.

Add a visible project inquiry CTA section:

**Heading:** Planning a Cleanroom Project?

**Text:** “For cleanroom project inquiries and quotation requests, please share your project requirements with our team.”

**Button:** Get a Project Quote

**Destination:** `https://gcccleanroom.com/get-a-quote/`

Use a clear, contextual link. Do not replace the Contact page with the Get a Quote form and do not remove general contact information.

## 7. URL, redirect and canonical requirements

Before implementation, inspect the actual redirect source (WordPress, plugin, server, CDN or other rule) and preserve unrelated redirects.

Required end state:
- `https://gcccleanroom.com/get-a-quote/` returns HTTP 200 directly.
- It no longer 301-redirects to `/contact/`.
- The page has a self-referencing canonical to the exact HTTPS URL.
- No redirect loop, conflicting redirect or duplicate canonical is introduced.
- Existing `/contact/` continues to return HTTP 200 and remains independently accessible.
- Contact CTA points to the standalone Get a Quote page.

Do not remove or rewrite unrelated redirect rules.

## 8. Internal links and conversion path

- Contact page → Get a Quote page via **Get a Project Quote** CTA.
- Get a Quote page hero CTA → inquiry form anchor.
- Get a Quote page final CTA → inquiry form anchor.
- Relevant cleanroom product/category pages may link to this page using **Get a Quote** or contextually descriptive project inquiry anchors.
- Do not force unrelated sitewide links or alter the main navigation as part of this page task unless separately authorized.

## 9. Technical and acceptance checklist

A page is not complete merely because it is published. Verify all of the following on the live website:

1. The page is published at the exact URL `/get-a-quote/`.
2. The URL returns HTTP 200 directly, not a redirect.
3. The Contact page remains live and retains its general contact functions.
4. The Contact page's **Get a Project Quote** CTA points to the new page.
5. Hero and final CTAs reach the form correctly.
6. Required and optional fields behave as specified.
7. Required-field and email validation work.
8. A real test submission is accepted by the form system.
9. Notification reaches `jim@gzkunling.com`; record the actual test result.
10. Success and failure states are truthful and understandable.
11. Spam protection is active.
12. Privacy consent links to the verified Privacy Policy.
13. Any upload feature, if enabled, passes security and access-control checks.
14. Desktop, tablet and mobile layouts are checked.
15. No broken links, missing images, placeholder text or layout overflow.
16. SEO title, meta description, H1, canonical and indexability are correct.
17. The page is present in the XML sitemap after publication.
18. No unrelated redirects, pages, forms or settings were changed.

## 10. Implementation report and operations record

After implementation, report:
- Published page URL.
- Screenshot(s) of the full page on desktop and mobile.
- Sections implemented and any approved deviations.
- WordPress form plugin/system used.
- Whether file upload was included and how it is secured.
- Actual test submission result.
- Actual notification email delivery result to `jim@gzkunling.com`.
- Contact page CTA result.
- HTTP status and redirect verification.
- Canonical, indexability and sitemap verification.
- Any remaining issues or unverified items.

Record the implementation date, actual changes, test evidence, acceptance status and unresolved issues in `06-operations/`. Keep this specification as the planning baseline; do not mark implementation as complete until the live checks pass.

## 11. Explicit exclusions

This task does not authorize or require:
- Replacing or redesigning the entire website theme.
- Rebuilding the main navigation.
- Modifying unrelated product/category pages.
- Publishing the eight Pass Box drafts.
- Changing unrelated redirects, URL structures or SEO settings.
- Installing plugins or changing site-wide mail/security settings without separate authorization.
- Inventing customer projects, factory capabilities, certifications, technical guarantees, response-time commitments or project outcomes.
