# Careers in Economics: ongoing work notes

## How to update

29/11/2026: Instruction process

-- Get whatever URLs for jobs you want to include
-- Add the URLs to the bottom of the workflow_jobs_URLs.csv file
-- Open the Copilot thread
-- Using File Explorer, copy the six files with the word "workflow_" in the file name and tell Copilot "Run workflow"
-- Copy (keep the originals in the main folder) the six files into the "workflow_files_previous" folder
-- Download the resulting files that Copilot produces
-- Copy the downloaded files into main folder
-- Read the "workflow_report.md" file. If there is any issue with any of the jobs, then I will need to save a PDF copy
    -- For now, I need to upload any PDFs that I have downloaded to the Copilot thread
    -- Ask Copilot to run the workflow again, taking stock of the PDFs
-- (if necessary) copy the downloaded files into the main folder again
-- move any PDFs of the jobs into the "processed" folder within the "workflow_manual_sources" folder
-- test the website locally
    -- use the "Go live" function from the Live Server extension (you can also ask an AI tool about getting a Python engine to do the job instead)
-- Send whichever files you need to GitHub (https://chartsandhumanities.github.io/careers-in-economics/), using these commands in the terminal

      git add .
      git commit -m "Update Careers in Economics"
      git push

28/11/2026

AF summary

-- can AI translate jobs in other languages?
-- Screen shots for inaccessible vacancies?
-- Does the jobs_URL.csv file need to live online somewhere? That way, I can just paste new URLs directly into it
-- Python script to automate the workflow 
  -- How do you get the files on GitHub to be updated automatically? Do you authorise a git push as part of the worklow?
-- Google Analytics?
-- Get a careers in economics domain .com?
-- what about duplicates?
-- what about when the deadline for a role ends?

## Vacancy processing

### Alternative inputs for inaccessible vacancies

Investigate whether the vacancy-processing workflow can use alternative source formats when a vacancy webpage cannot be retrieved reliably.

Possible inputs to test:

- PDF copies of vacancy advertisements
- screenshots of vacancy pages
- image-based screen grabs
- copied vacancy text

Test whether the existing processing instructions can produce the same JSON record from these sources as from a directly accessible webpage.

Consider whether the workflow should follow a fallback sequence:

1. Attempt to retrieve the vacancy URL.
2. If retrieval fails, look for another reliable source for the same vacancy.
3. If this fails, process a supplied PDF, screenshot or copied job description.
4. Populate the normal JSON schema regardless of the source format.
5. Do not invent unavailable information.

## Workflow automation

Investigate whether the current semi-manual workflow can eventually be automated.

Current workflow:

jobs_URLs.csv
→ instructions_for_AI.md
→ taxonomy files
→ vacancy retrieval and AI processing
→ existing jobs.json
→ updated jobs.json
→ website

Possible future approach:

- Python script to coordinate the workflow
- identify URLs not already contained in jobs.json
- retrieve vacancy information
- send the vacancy information through the AI processing instructions
- validate the returned JSON
- append new records
- reassess vacancy_status for existing records
- save a new jobs.json
- retain a human review step before publication

Longer term, investigate whether this could become an AI-based agent or scheduled process.

Do not automate vacancy discovery initially. Continue to curate the URLs manually.

## Website analytics

Investigate adding Google Analytics to the website.

Questions to explore:

- Set up a Google Analytics 4 property for Careers in Economics.
- Add the Google tag to the website.
- Track basic measures such as users, sessions and page views.
- Consider useful events such as clicks on vacancy links.
- Consider whether filter use and "Read more" interactions should be tracked.
- Check UK privacy and cookie requirements before deploying analytics publicly.
- Decide whether Google Analytics is appropriate or whether a more privacy-focused analytics service would suit the project better.