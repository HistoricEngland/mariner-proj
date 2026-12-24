# Marine HER Project

This is the top level Arches project for the Marine HER system.

## Installing for Development

For development purposes, either use the instructions for developing an Arches project or use the arches-containers configuration included in this repository.

**For development using included arches-container configuration:**
 
This repository includes an `arches-containers` project configuration, so you can import, activate, and start the system as follows:

1. Ensure Docker is installed and running.
2. Navigate to your workspace directory (the root where your projects and containers live).
3. Set up a virtual environment
4. Clone the repository

   ```bash
   git clone https://github.com/HistoricEngland/mariner-proj.git
   ```
5. Import the arches-container project configuration:

   ```bash
   act import -p mariner_proj
   ```
   > ⚠️ There known issue with `arches-containers==1.1.2` where the `-p` parameter for import does not correctly install the project. Please use `act import` and then select the project from the interactive list instead. Choose the option NOT to generate a new hash when asked. 

4. Activate the project:

   ```bash
   act activate -p mariner_proj
   ```

5. Start the system:

   ```bash
   act up
   ```

6. Once setup and webpack builds are complete, open a browser and navigate to `http://localhost:8002` or use `act view` in a terminal to open the project in your default browser.

For more details, see the [arches-containers documentation](../arches-containers/readme.md).

## Shared UI

The `arches-he-common-ui` extension supplies the landing page and `partials/appinsights.htm`. Keep both `common_ui_settings` and Marine HER's `project_settings` context processors enabled: the shared templates and password reset footer links use the `COMMON_UI_*` settings, while Marine HER's login, manager, and analytics templates still use `proj_settings`.

The shared hero expects `COMMON_UI_HERO_IMAGE_URL` to resolve to a browser URL, not a path relative to the project. Marine HER resolves its image from `media/img/landing/featurette1.png` through Django staticfiles when rendering the page.

The shared UI, login, and manager pages use the same footer URLs. Set these environment variables for the Django process to override the defaults:

| Footer link | Environment variable |
| --- | --- |
| Accessibility | `MARINER-URL-ACCESSIBILITY-STATEMENT` |
| Privacy policy | `MARINER-URL-PRIVACY-POLICY` |
| Terms and conditions | `MARINER-URL-TERMS-AND-CONDITIONS` |

If a variable is unset, its link keeps the existing default URL.
