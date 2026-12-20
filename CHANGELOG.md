## v0.2.2 (2026-12-20)

### CI

- customize commitizen config to allow all commit types in changelog

### Documentation

- rebuild changelog with all commit types

## v0.2.1 (2026-12-20)

## v0.2.0 (2026-12-20)

### Build

- upgrade versions
- refactor wrangler scripts
- add format check to lint command

### CI

- optimize jobs execution
- use bot token instead
- fix url on ci token
- split deploy stages and make prod optional
- add automated tagging
- add automated tagging

### Chore

- update dependencies

### Documentation

- add a changelog
- fix text clipping in Agents.md

### Feature

- add link to notebook
- add projects carousel
- add one more project to projects data

### Fix

- make canonical url absolute
- make the center div in nav and footer properly centered
- fix landing overflow on small screens
- fix cards on small screens

### Refactor

- remove unused or dead css code

### Style

- update code for new linting rules

## v0.1.0 (2026-09-14)

### Build

- **gitlab-ci**: add cv builder to the pipeline
- **makefile**: add cv building to Makefile
- output requirments without editable package
- **pyproject**: add author information
- **gitignore**: add .wrangler directory to git ingore
- **Wrangler**: add container to use cloudflare Wrangler for deployments
- **pyproject**: increase the minimum test coverage to 80
- **pyproject**: add dev tools configuration to pyproject
- **make**: fix wrong mypy target folder in Makefile
- **build**: move constants to constant module
- update pyproject
- **make**: add removal of build folder to clean order
- **make**: update Makefile
- **build.py**: add build scritp
- **Makefile**: add Makefile
- **requirements.txt**: add requirements.txt

### CI

- **gitlab-ci**: add job deployment to cloudflare pages
- fix build stage
- **deploy**: add deployment to pages
- **.gitlab-ci.yml**: add gitlab ci configuration

### Chore

- add dependency fpdf2
- add ASD-STE100 directive to AGENTS.md
- add exta fonts
- add project setup

### Documentation

- **README**: update readme
- add AGENTS.md CODE_OF_CONDUCT.md CONTRIBUTING.md and LICENSE

### Feature

- **qr**: add qr page and formating
- **cv**: add script to build cv pdf
- **fonts**: add bold font to static files
- **style**: add styling to the error page
- **404**: update the html of the 404 page
- **data**: split data into separate files
- **pages**: add pages directory with main pages
- **static**: add css styling
- **static**: add javascript file
- **templates**: add all the templates for the website
- **build**: add support for pages layout and multiple data files
- **minify**: add minifiers for html css and javascript
- **templates**: add remaining templetes
- **templates**: add footer and index template
- **fonts**: add fonts
- add robots.txt sitemap and webmanifest
- **scripts**: add css minizer script
- **images**: add images files
- add style.css and script.js
- **.pre-commit-config.yaml**: add pre-commit configuration

### Fix

- **image**: fix color of the image on the landing page

### Refactor

- **data**: update data for new structure
- **build**: move data laoding into separate module for reusability

### Style

- remove underscore from download cv button

### Test

- **cv**: add tests to cv builder
- **data**: add tests to data module
- **pyproject**: update pytest configuration
- add tests for scripts
- **css_minimizer**: add tests to css minimizer script
- **build**: add tests to build script
