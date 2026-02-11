# Work Report: Jekyll Portfolio Setup - Get started

This report summarizes the tasks performed to set up and populate the Jekyll-based portfolio website.

## 1. Initial Configuration

- **`_config.yml`:** The main configuration file was updated with my personal information based on the provided CV.
  - `title`: Set to "Mon_Portfolio | Guy Junior Calvet".
  - `email`: Set to your email address.
  - `description`: Updated with the professional summary from your CV.
  - `github_username`: Updated to "Mon_GitHub".

## 2. Content Creation from CV

- **Project Posts:** Based on the "Projets phares académiques" section of my CV, the following project posts were created in the `_posts` directory:
  - `2026-02-11-keycube.markdown`
  - `2025-12-01-mini-arcade.markdown`
  - `2025-08-01-application-bd.markdown`
  - `2024-12-01-tableau-de-bord.markdown`

- **About Page:** The `about.markdown` page was updated to include the following sections from my CV:
  - Compétences (Skills)
  - Expériences (Experience)
  - Éducation (Education)
  - Activités (Activities)
  - Langues (Languages)
  - Références (References)

## 3. Content Synchronization from Streamlit App

After we provided the source code for my Streamlit portfolio, We synchronized the content to ensure the Jekyll site was up-to-date.

- **New Project Post:** A new post was created for a project that was in my Streamlit app but not in the initial CV version:
  - `2026-02-11-classification-clients-images.markdown`

- **Updated Project Posts:** The existing posts were updated with more detailed descriptions, technology stacks, and direct links to the GitHub repositories:
  - `2025-12-01-mini-arcade.markdown`
  - `2025-08-01-application-bd.markdown` (Updated to reflect the "Rotaract_de_Delmas_Shiny" project)

- **Content Cleanup:** The `2024-12-01-tableau-de-bord.markdown` post was removed as it was not present in the more recent Streamlit portfolio, ensuring the site reflects your latest work.

## 4. Technical Adjustments & Server Management

- **Dependency Installation:** The `bundle install` command was run to install the necessary gems for the Jekyll project, resolving initial server startup errors.
- **Server Execution:** The Jekyll development server was started, allowing to preview the website locally at `http://127.0.0.1:4000`. The server was run with the `--livereload` option to ensure changes were visible immediately.

## Partial Result

The Jekyll portfolio website is not yet fully updated with my personal information, skills, and detailed project descriptions, reflecting the content of your most recent CV and Streamlit portfolio. The site is running locally for you to review.