# Add Marvin and Jessee 2027 Profiles Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** Add complete 2027 participant profiles for Marvin J. Quispe and Jessee Steele to the CV4Ecology students page.

**Architecture:** Extend the existing `bio-container` markup on `editions/2027/students.html`, using the two new JPGs under `assets/images/people/students/2027/` and remove both names from the “Other participants” list.

**Tech Stack:** Static HTML, Jekyll-compatible assets.

**Spec:** Approved short design for this conversation: add two profile cards with Excel information and images, without changing the page layout or other participant content.

## Global Constraints

- Preserve the existing `bio-container` structure and profile field order: image, name, affiliation, biography, project.
- Use the existing image paths for Marvin and Jessee.
- Keep all other participant profiles and page navigation unchanged.
- Remove Marvin J. Quispe and Jessee Steele only from the “Other participants” list.

## Review Focus

- Incorrect or swapped Excel data: verify each name appears beside the matching affiliation, bio, project, and image.
- Encoding: preserve accented text in HTML through named entities where required.
- Missing or broken images: verify both 2027 image paths resolve.
- Placeholder cleanup: both names must not remain in “Other participants.”
- Repository scope: no files outside the target HTML page and session plan should change.

---

### Task 1: Add the Marvin and Jessee profiles

**Files:**
- Modify: `editions/2027/students.html`
- Test: targeted HTML and file checks from the repository root

**Interfaces:**
- Consumes: exact participant text from `data/cv4ecology 2027_ Participant information.xlsx` and the new Marvin/Jeesse image files.
- Produces: one `bio-container` for Marvin J. Quispe and one for Jessee Steele; removes both names from “Other participants.”

- [ ] **Step 1: Insert Marvin J. Quispe before the final horizontal rule**

Add this profile card immediately before the `<hr />` that precedes “Other participants”:

```html
<div class="bio-container">
    <span class="image left"><img src="../../assets/images/people/students/2027/marvin-quispe.jpg" alt="Marvin J. Quispe" width="100" /></span>
    <h3>Marvin J. Quispe</h3>
    <p><i>Conservación Amazónica - ACCA &amp; SERVIR Tropical South America</i></p>
    <p class="bio">I am an environmental engineer specializing in Earth system science. I currently work as a Senior Data Scientist at Conservación Amazónica - ACCA and SERVIR Tropical South America. My work focuses on integrating geospatial data, climate information, and satellite imagery with data science and artificial intelligence methods to monitor environmental crimes and threats in the Peruvian Amazon, including illegal logging, illegal mining, road infrastructure expansion, deforestation, illicit crops, and forest fires, among others. In addition, my main research interests focus on the development and application of mathematical, computational, and artificial intelligence methods to understand Earth system processes, strengthen environmental monitoring systems, and generate information that contributes to decision-making and ecosystem conservation.</p>
    <p class="bio"><strong>Project:</strong> My project aims to develop an early-warning system based on satellite imagery and artificial intelligence for the large-scale monitoring of logging activities, timber yards, and road construction throughout the Peruvian Amazon. My proposal involves the use of Sentinel-2 and PlanetScope satellite imagery, along with computer vision and semantic segmentation techniques, to identify and spatially delineate these activities. I seek to develop an efficient pipeline, that includes a trained artificial intelligence model, capable of periodically processing satellite imagery and generating monthly maps of the detected activities. This will enable the establishment of a continuous monitoring system for forestry activity and changes associated with road infrastructure, with the goal of strengthening surveillance of environmental threats and crimes in the Peruvian Amazon.</p>
</div>
```

- [ ] **Step 2: Insert Jessee Steele after Marvin**

Add this profile card immediately after Marvin’s card and before the final horizontal rule:

```html
<div class="bio-container">
    <span class="image left"><img src="../../assets/images/people/students/2027/jessee-steele.jpg" alt="Jessee Steele" width="100" /></span>
    <h3>Jessee Steele</h3>
    <p><i>University of Virginia</i></p>
    <p class="bio">I am a second-year Ph.D. student and National Science Foundation Graduate Research Fellow at the University of Virginia. I am broadly interested in how climate change affects terrestrial ecosystem disturbance and recovery cycles. As an undergraduate, I trained in ecosystem ecology and biogeochemistry at Hubbard Brook Experimental Forest and Lawrence Berkeley National Lab. After graduating from Duke University, I worked as a consultant on environmental policy for the federal government. I am particularly curious how our understanding of ecological processes is constrained by the scale of our observations (e.g., field data being too local to generalize; remote sensing data being too coarse to specify).</p>
    <p class="bio"><strong>Project:</strong> My current project seeks to map individual standing dead trees across the American West from 2009 to 2023 and investigate the consequences of tree mortality for forest ecosystem function. Contemporary studies debate the best way to accurately map dead trees, but very few actually apply these models to generate ecologically meaningful discussion. One distinct strength that aerial mortality maps provide over satellite remote sensing is the ability to identify tree mortality in areas with vegetated understories that have high near infrared reflectance. By comparing my maps with satellite records, I will investigate how tree mortality affects snow pack content and duration, helping us understand how tree mortality affects the vulnerable water resources of the west.</p>
</div>
```

- [ ] **Step 3: Remove both names from “Other participants”**

In the `ul` below “Other participants,” retain only Molly Corder.

- [ ] **Step 4: Verify the HTML and assets**

Run:

```powershell
python -c "from pathlib import Path; p=Path('editions/2027/students.html'); s=p.read_text(encoding='utf-8'); assert s.count('Marvin J. Quispe') >= 2; assert s.count('Jessee Steele') >= 2; assert 'marvin-quispe.jpg' in s and 'jessee-steele.jpg' in s; assert Path('assets/images/people/students/2027/marvin-quispe.jpg').is_file(); assert Path('assets/images/people/students/2027/jessee-steele.jpg').is_file(); print('2027 profiles verified')"
```

Expected: `2027 profiles verified`.
